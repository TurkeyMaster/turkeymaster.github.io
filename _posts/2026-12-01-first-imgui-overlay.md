---
title: "Getting Your First Overlay Up In-Game: A DX11 ImGui Menu in an Unreal Engine Game"
date: 2026-12-01 08:00:00 -0800
categories: [Guides, Game Reversing]
tags: [unreal-engine, imgui, minhook, directx11, cpp, dll, single-player]
description: Step two after dumping an SDK. Set up a Visual Studio DLL project, hook DirectX 11's Present with MinHook, and get an ImGui menu with keybinds and an FPS/time/resolution overlay drawing inside a single-player Unreal Engine game.
---

In the [last post](/posts/unreal-sdk-to-trainer/), I covered why Unreal Engine games expose their own internals and how a dumper like Dumper-7 turns that into a C++ SDK. Before you use any of that SDK, you need something more basic: **a way to draw inside the game.**

This post gets you there. By the end, you'll inject a DLL and get:

- An ImGui menu with a **Hello World** tab and a **Misc** tab
- A **menu key** and an **unload key** you can rebind from the menu
- An in-game overlay showing **FPS**, the **time**, your **resolution**, and a **watermark**, each with its own on/off switch

Nothing here touches game memory yet. That's on purpose. Once this shell works, every feature after it is just more code in the menu.

> Use a **single-player** game you own, **with no anti-cheat**, played offline. Don't inject into online games or anything protected by anti-cheat. You'll get banned, and that's not what this is for.
{: .prompt-warning }

## What you need

- **A single-player Unreal Engine game with no anti-cheat** that you've already dumped with Dumper-7 without errors. If the dump was clean, the game is a good first target.
- **The game running in DirectX 11.** Most UE4 games default to it. Many UE5 games default to DX12 but still ship DX11: add `-dx11` to the game's Steam launch options. (DX12 needs more setup, so it gets its own post.)
- **Visual Studio 2022** with the "Desktop development with C++" workload.
- **[Dear ImGui](https://github.com/ocornut/imgui)**: download the latest release source.
- **[MinHook](https://github.com/TsudaKageyu/minhook)**: download the source.
- **A DLL injector.** Any basic `LoadLibrary` injector works.

## How it works

Before setting anything up, here's the idea in four lines:

1. Every DirectX 11 game calls **`IDXGISwapChain::Present`** once per frame to show the finished image.
2. We **hook** `Present` with MinHook, so the game calls *our* function first.
3. In our function, we draw the ImGui menu on top of the game's frame, then call the real `Present`.
4. We also hook the game window's **message handler** (`WndProc`), so ImGui gets mouse and keyboard input.

The only tricky part is *finding* `Present`. It's a function in the swap chain's vtable, and every DX11 swap chain shares the same vtable. So we create our own throwaway device and swap chain, read slot 8 (`Present`) and slot 13 (`ResizeBuffers`) from its vtable, then throw it away. Those addresses are the same ones the game uses.

## Step 1: Create the project

1. In Visual Studio, create a new project: **Dynamic-Link Library (DLL)**, C++. Call it something like `FirstOverlay`.
2. At the top, set the configuration to **Release** and the platform to **x64**. Unreal games are 64-bit, and a 32-bit DLL won't load.
3. Delete the generated `dllmain.cpp`, `pch.h`, `pch.cpp`, and `framework.h`. We'll write our own.

Set up the folders like this:

```text
FirstOverlay/
├── src/
│   └── main.cpp
└── external/
    ├── imgui/
    │   ├── imgui.cpp, imgui.h, imgui_draw.cpp, imgui_tables.cpp,
    │   │   imgui_widgets.cpp, imgui_internal.h, imconfig.h,
    │   │   imstb_rectpack.h, imstb_textedit.h, imstb_truetype.h
    │   └── backends/
    │       ├── imgui_impl_dx11.cpp, imgui_impl_dx11.h
    │       └── imgui_impl_win32.cpp, imgui_impl_win32.h
    └── minhook/
        ├── include/MinHook.h
        └── src/  (buffer.c, buffer.h, hook.c, trampoline.c, trampoline.h,
                   hde/hde32.c, hde/hde64.c and the hde headers)
```

Add every `.cpp` and `.c` file above to the project (right-click the project → **Add → Existing Item**). Compiling MinHook from source avoids library version mismatches.

## Step 2: Project settings

Right-click the project → **Properties**, with **Configuration: Release** and **Platform: x64** selected:

| Setting | Where | Value |
|---|---|---|
| C++ standard | C/C++ → Language | `ISO C++20` (or `Preview - Latest`, which the Dumper-7 SDK wants later) |
| Precompiled headers | C/C++ → Precompiled Headers | `Not Using Precompiled Headers` |
| Include directories | C/C++ → General → Additional Include Directories | `$(ProjectDir)external\imgui;$(ProjectDir)external\imgui\backends;$(ProjectDir)external\minhook\include` |
| Output type | General → Configuration Type | `Dynamic Library (.dll)` |

`d3d11.lib` is linked from the code with a `#pragma`, so there's nothing to add under the linker settings.

## Step 3: The code

Here's all of `src/main.cpp`. It's about 300 lines, and each part is explained after the listing.

```cpp
// main.cpp - a minimal DirectX 11 ImGui overlay
#include <Windows.h>
#include <d3d11.h>
#include <atomic>
#include <cstdio>
#include <ctime>

#include "MinHook.h"
#include "imgui.h"
#include "imgui_impl_win32.h"
#include "imgui_impl_dx11.h"

#pragma comment(lib, "d3d11.lib")

extern IMGUI_IMPL_API LRESULT ImGui_ImplWin32_WndProcHandler(HWND, UINT, WPARAM, LPARAM);

// ------------------------------------------------------------------
// Settings
// ------------------------------------------------------------------
namespace Settings
{
    int  MenuKey        = VK_INSERT;
    int  UnloadKey      = VK_END;
    bool ShowFPS        = true;
    bool ShowTime       = true;
    bool ShowResolution = true;
    bool ShowWatermark  = true;
}

// ------------------------------------------------------------------
// State
// ------------------------------------------------------------------
using Present_t       = HRESULT(__stdcall*)(IDXGISwapChain*, UINT, UINT);
using ResizeBuffers_t = HRESULT(__stdcall*)(IDXGISwapChain*, UINT, UINT, UINT, DXGI_FORMAT, UINT);

static Present_t       oPresent       = nullptr;
static ResizeBuffers_t oResizeBuffers = nullptr;

static HMODULE                 gModule  = nullptr;
static HWND                    gWindow  = nullptr;
static WNDPROC                 oWndProc = nullptr;
static ID3D11Device*           gDevice  = nullptr;
static ID3D11DeviceContext*    gContext = nullptr;
static ID3D11RenderTargetView* gRTV     = nullptr;

static bool              gInit      = false;
static bool              gShowMenu  = true;
static std::atomic<bool> gUnload    = false;
static int*              gRebinding = nullptr;   // which key we're rebinding, if any

// ------------------------------------------------------------------
// Keyboard
// ------------------------------------------------------------------
static bool gKeyDown[256]{};
static bool gKeyPrev[256]{};

static void UpdateKeys()
{
    for (int vk = 1; vk < 256; ++vk)
    {
        gKeyPrev[vk] = gKeyDown[vk];
        gKeyDown[vk] = (GetAsyncKeyState(vk) & 0x8000) != 0;
    }
}

// True only on the frame the key goes down, not while it's held
static bool Pressed(int vk) { return gKeyDown[vk] && !gKeyPrev[vk]; }

static const char* KeyName(int vk)
{
    static char buf[64];
    UINT scan = MapVirtualKeyA(vk, MAPVK_VK_TO_VSC);
    switch (vk)   // these need the "extended key" bit or they show numpad names
    {
    case VK_INSERT: case VK_DELETE: case VK_HOME: case VK_END:
    case VK_PRIOR:  case VK_NEXT:   case VK_LEFT: case VK_RIGHT:
    case VK_UP:     case VK_DOWN:
        scan |= 0x100;
        break;
    }
    if (GetKeyNameTextA(static_cast<LONG>(scan << 16), buf, sizeof(buf)) == 0)
        snprintf(buf, sizeof(buf), "Key 0x%02X", vk);
    return buf;
}

static void HandleKeys()
{
    UpdateKeys();

    if (gRebinding)   // waiting for a new key from the Misc tab
    {
        if (Pressed(VK_ESCAPE)) { gRebinding = nullptr; return; }
        for (int vk = 0x08; vk < 256; ++vk)   // skips the mouse buttons (0x01-0x06)
        {
            if (Pressed(vk)) { *gRebinding = vk; gRebinding = nullptr; break; }
        }
        return;
    }

    if (Pressed(Settings::MenuKey))   gShowMenu = !gShowMenu;
    if (Pressed(Settings::UnloadKey)) gUnload = true;
}

// ------------------------------------------------------------------
// Drawing
// ------------------------------------------------------------------
static void ApplyStyle()
{
    ImGui::StyleColorsDark();
    ImGuiStyle& s = ImGui::GetStyle();
    s.WindowRounding = s.FrameRounding = s.TabRounding = s.GrabRounding = 0.0f;

    const ImVec4 red(0.85f, 0.15f, 0.15f, 1.0f);
    const ImVec4 darkRed(0.45f, 0.08f, 0.08f, 1.0f);
    s.Colors[ImGuiCol_TitleBgActive] = red;
    s.Colors[ImGuiCol_Tab]           = darkRed;
    s.Colors[ImGuiCol_TabHovered]    = red;
    s.Colors[ImGuiCol_Button]        = darkRed;
    s.Colors[ImGuiCol_ButtonHovered] = red;
    s.Colors[ImGuiCol_CheckMark]     = red;
}

static void ShadowText(ImDrawList* dl, ImVec2 pos, ImU32 col, const char* text)
{
    dl->AddText(ImVec2(pos.x + 1, pos.y + 1), IM_COL32(0, 0, 0, 200), text);
    dl->AddText(pos, col, text);
}

static void DrawOverlay()
{
    ImDrawList* dl  = ImGui::GetBackgroundDrawList();
    ImGuiIO&    io  = ImGui::GetIO();
    const ImU32 red = IM_COL32(230, 40, 40, 255);
    const float pad = 8.0f;
    char buf[64];

    if (Settings::ShowResolution)   // top left
    {
        snprintf(buf, sizeof(buf), "%.0f x %.0f", io.DisplaySize.x, io.DisplaySize.y);
        ShadowText(dl, ImVec2(pad, pad), red, buf);
    }
    if (Settings::ShowFPS)          // top center
    {
        snprintf(buf, sizeof(buf), "FPS: %.0f", io.Framerate);
        float w = ImGui::CalcTextSize(buf).x;
        ShadowText(dl, ImVec2((io.DisplaySize.x - w) * 0.5f, pad), red, buf);
    }
    if (Settings::ShowTime)         // top right
    {
        std::time_t now = std::time(nullptr);
        std::tm local{};
        localtime_s(&local, &now);
        std::strftime(buf, sizeof(buf), "%I:%M:%S %p", &local);
        float w = ImGui::CalcTextSize(buf).x;
        ShadowText(dl, ImVec2(io.DisplaySize.x - w - pad, pad), red, buf);
    }
    if (Settings::ShowWatermark)    // bottom center
    {
        const char* mark = "[My First Overlay]";
        ImVec2 sz = ImGui::CalcTextSize(mark);
        ShadowText(dl, ImVec2((io.DisplaySize.x - sz.x) * 0.5f, io.DisplaySize.y - sz.y - pad), red, mark);
    }
}

static void KeybindRow(const char* label, int* key)
{
    ImGui::PushID(label);
    ImGui::TextUnformatted(label);
    ImGui::SameLine(140);
    const char* text = (gRebinding == key) ? "Press a key... (Esc cancels)" : KeyName(*key);
    if (ImGui::Button(text, ImVec2(240, 0)))
        gRebinding = key;
    ImGui::PopID();
}

static void DrawMenu()
{
    ImGui::SetNextWindowSize(ImVec2(460, 320), ImGuiCond_FirstUseEver);
    if (!ImGui::Begin("My First Overlay", &gShowMenu, ImGuiWindowFlags_NoCollapse))
    {
        ImGui::End();
        return;
    }

    if (ImGui::BeginTabBar("tabs"))
    {
        if (ImGui::BeginTabItem("Hello World"))
        {
            ImGui::TextUnformatted("Hello, world! This menu is running inside the game.");
            ImGui::Text("Press %s to hide or show it.", KeyName(Settings::MenuKey));
            ImGui::EndTabItem();
        }

        if (ImGui::BeginTabItem("Misc"))
        {
            ImGui::SeparatorText("Keybinds");
            KeybindRow("Menu key", &Settings::MenuKey);
            KeybindRow("Unload key", &Settings::UnloadKey);

            ImGui::SeparatorText("Overlay");
            ImGui::Checkbox("Show FPS", &Settings::ShowFPS);
            ImGui::Checkbox("Show time", &Settings::ShowTime);
            ImGui::Checkbox("Show resolution", &Settings::ShowResolution);
            ImGui::Checkbox("Show watermark", &Settings::ShowWatermark);

            ImGui::Separator();
            if (ImGui::Button("Unload"))
                gUnload = true;
            ImGui::EndTabItem();
        }
        ImGui::EndTabBar();
    }
    ImGui::End();
}

// ------------------------------------------------------------------
// Hooks
// ------------------------------------------------------------------
static LRESULT CALLBACK hkWndProc(HWND hwnd, UINT msg, WPARAM wp, LPARAM lp)
{
    if (gInit)
    {
        ImGui_ImplWin32_WndProcHandler(hwnd, msg, wp, lp);

        if (gShowMenu)   // keep clicks and typing meant for the menu away from the game
        {
            ImGuiIO& io   = ImGui::GetIO();
            bool isMouse  = msg >= WM_MOUSEFIRST && msg <= WM_MOUSELAST;
            bool isKey    = msg >= WM_KEYFIRST && msg <= WM_KEYLAST;
            if ((isMouse && io.WantCaptureMouse) || (isKey && io.WantCaptureKeyboard))
                return TRUE;
        }
    }
    return CallWindowProcW(oWndProc, hwnd, msg, wp, lp);
}

static void CreateRenderTarget(IDXGISwapChain* sc)
{
    ID3D11Texture2D* back = nullptr;
    if (SUCCEEDED(sc->GetBuffer(0, __uuidof(ID3D11Texture2D), reinterpret_cast<void**>(&back))))
    {
        gDevice->CreateRenderTargetView(back, nullptr, &gRTV);
        back->Release();
    }
}

static HRESULT __stdcall hkPresent(IDXGISwapChain* sc, UINT sync, UINT flags)
{
    if (gUnload)
        return oPresent(sc, sync, flags);

    if (!gInit)
    {
        // Fails on a DX12 swap chain, so we just pass through instead of crashing
        if (FAILED(sc->GetDevice(__uuidof(ID3D11Device), reinterpret_cast<void**>(&gDevice))))
            return oPresent(sc, sync, flags);
        gDevice->GetImmediateContext(&gContext);

        DXGI_SWAP_CHAIN_DESC desc{};
        sc->GetDesc(&desc);
        gWindow = desc.OutputWindow;
        CreateRenderTarget(sc);

        ImGui::CreateContext();
        ImGui::GetIO().IniFilename = nullptr;   // don't write imgui.ini into the game folder
        ApplyStyle();
        ImGui_ImplWin32_Init(gWindow);
        ImGui_ImplDX11_Init(gDevice, gContext);

        oWndProc = reinterpret_cast<WNDPROC>(
            SetWindowLongPtrW(gWindow, GWLP_WNDPROC, reinterpret_cast<LONG_PTR>(hkWndProc)));
        gInit = true;
    }

    HandleKeys();

    if (!gRTV)
        return oPresent(sc, sync, flags);

    ImGui::GetIO().MouseDrawCursor = gShowMenu;   // games usually hide the Windows cursor
    ImGui_ImplDX11_NewFrame();
    ImGui_ImplWin32_NewFrame();
    ImGui::NewFrame();

    DrawOverlay();
    if (gShowMenu)
        DrawMenu();

    ImGui::Render();
    gContext->OMSetRenderTargets(1, &gRTV, nullptr);
    ImGui_ImplDX11_RenderDrawData(ImGui::GetDrawData());

    return oPresent(sc, sync, flags);
}

static HRESULT __stdcall hkResizeBuffers(IDXGISwapChain* sc, UINT count, UINT w, UINT h,
                                         DXGI_FORMAT fmt, UINT flags)
{
    // The game is resizing its back buffer (alt-tab, resolution change, fullscreen toggle).
    // Our render target view points at the old buffer, so drop it first.
    if (gRTV)
    {
        gContext->OMSetRenderTargets(0, nullptr, nullptr);
        gRTV->Release();
        gRTV = nullptr;
    }

    HRESULT hr = oResizeBuffers(sc, count, w, h, fmt, flags);
    if (SUCCEEDED(hr) && gInit)
        CreateRenderTarget(sc);
    return hr;
}

// ------------------------------------------------------------------
// Finding Present: make a throwaway swap chain and read its vtable
// ------------------------------------------------------------------
static bool GetSwapChainFunctions(void** outPresent, void** outResize)
{
    WNDCLASSEXW wc{ sizeof(wc), CS_CLASSDC, DefWindowProcW, 0, 0, GetModuleHandleW(nullptr),
                    nullptr, nullptr, nullptr, nullptr, L"FirstOverlayDummy", nullptr };
    RegisterClassExW(&wc);
    HWND hwnd = CreateWindowW(wc.lpszClassName, L"", WS_OVERLAPPEDWINDOW,
                              0, 0, 100, 100, nullptr, nullptr, wc.hInstance, nullptr);

    DXGI_SWAP_CHAIN_DESC sd{};
    sd.BufferCount       = 1;
    sd.BufferDesc.Format = DXGI_FORMAT_R8G8B8A8_UNORM;
    sd.BufferUsage       = DXGI_USAGE_RENDER_TARGET_OUTPUT;
    sd.OutputWindow      = hwnd;
    sd.SampleDesc.Count  = 1;
    sd.Windowed          = TRUE;
    sd.SwapEffect        = DXGI_SWAP_EFFECT_DISCARD;

    IDXGISwapChain*      sc  = nullptr;
    ID3D11Device*        dev = nullptr;
    ID3D11DeviceContext* ctx = nullptr;
    HRESULT hr = D3D11CreateDeviceAndSwapChain(nullptr, D3D_DRIVER_TYPE_HARDWARE, nullptr, 0,
                                               nullptr, 0, D3D11_SDK_VERSION, &sd,
                                               &sc, &dev, nullptr, &ctx);
    if (SUCCEEDED(hr))
    {
        void** vtable = *reinterpret_cast<void***>(sc);
        *outPresent = vtable[8];    // IDXGISwapChain::Present
        *outResize  = vtable[13];   // IDXGISwapChain::ResizeBuffers
    }

    if (sc)  sc->Release();
    if (ctx) ctx->Release();
    if (dev) dev->Release();
    DestroyWindow(hwnd);
    UnregisterClassW(wc.lpszClassName, wc.hInstance);
    return SUCCEEDED(hr);
}

// ------------------------------------------------------------------
// Entry
// ------------------------------------------------------------------
static DWORD WINAPI MainThread(LPVOID)
{
    void* present = nullptr;
    void* resize  = nullptr;
    if (!GetSwapChainFunctions(&present, &resize) || MH_Initialize() != MH_OK)
    {
        MessageBoxA(nullptr, "Couldn't set up the DirectX 11 hooks.", "FirstOverlay", MB_ICONERROR);
        FreeLibraryAndExitThread(gModule, 0);
    }

    MH_CreateHook(present, reinterpret_cast<void*>(&hkPresent), reinterpret_cast<void**>(&oPresent));
    MH_CreateHook(resize, reinterpret_cast<void*>(&hkResizeBuffers), reinterpret_cast<void**>(&oResizeBuffers));
    MH_EnableHook(MH_ALL_HOOKS);

    while (!gUnload)
        Sleep(50);

    // Unload: undo everything in the reverse order we set it up
    if (gInit)
        SetWindowLongPtrW(gWindow, GWLP_WNDPROC, reinterpret_cast<LONG_PTR>(oWndProc));
    MH_DisableHook(MH_ALL_HOOKS);
    Sleep(250);   // let any Present or WndProc call that's mid-flight finish

    if (gInit)
    {
        ImGui_ImplDX11_Shutdown();
        ImGui_ImplWin32_Shutdown();
        ImGui::DestroyContext();
        if (gRTV)     gRTV->Release();
        if (gContext) gContext->Release();
        if (gDevice)  gDevice->Release();
    }
    MH_Uninitialize();
    FreeLibraryAndExitThread(gModule, 0);
}

BOOL APIENTRY DllMain(HMODULE module, DWORD reason, LPVOID)
{
    if (reason == DLL_PROCESS_ATTACH)
    {
        gModule = module;
        DisableThreadLibraryCalls(module);
        if (HANDLE t = CreateThread(nullptr, 0, MainThread, nullptr, 0, nullptr))
            CloseHandle(t);
    }
    return TRUE;
}
```

## What each part does

### DllMain and MainThread

`DllMain` runs while Windows holds the **loader lock**, so you shouldn't do real work there. It only starts `MainThread` and returns. `MainThread` finds `Present`, installs the hooks, then waits until you press the unload key.

### Finding Present

`GetSwapChainFunctions` makes a hidden 100×100 window and a tiny DX11 swap chain for it. It reads slots **8** and **13** from that swap chain's vtable, then deletes everything. The vtable lives inside `dxgi.dll`, so those two addresses are exactly what the game calls every frame.

### hkPresent

This runs once per frame, right before the game shows its image.

- **On the first call,** it sets everything up. It pulls the game's real device and window from the swap chain, creates a render target for the back buffer, starts ImGui, and swaps in our `WndProc`.
- **On every call,** it checks your hotkeys, builds the ImGui frame (overlay first, then the menu), draws it onto the back buffer, and hands off to the real `Present`.

### hkResizeBuffers

When you alt-tab, change resolution, or toggle fullscreen, the game resizes its back buffer. Our render target still points at the old one, and if we don't release it, the resize fails and the game usually crashes. So we drop it, let the resize happen, and make a new one.

### hkWndProc

Windows sends mouse and keyboard messages to the game window. We pass a copy of each one to ImGui. While the menu is open, we swallow the ones ImGui wants, so clicking a checkbox doesn't also fire your weapon.

### Hotkeys and rebinding

`UpdateKeys` reads every key once per frame, and `Pressed` is true only on the frame a key goes *down*. Without that, holding Insert would flip the menu on and off every frame.

When you click a keybind button, `gRebinding` points at that setting. The next key you press becomes the new bind, and Esc cancels. It skips the mouse buttons, since you just used the left one to click the button.

### The overlay

The FPS, time, resolution, and watermark go on ImGui's **background draw list**, which draws straight to the screen with no window. FPS comes from `io.Framerate` (ImGui averages it for you), the resolution from `io.DisplaySize`, and the time from the system clock. The shadow under each line keeps it readable on bright scenes.

### Unloading

The unload key (End by default) or the Unload button sets `gUnload`. `hkPresent` immediately stops drawing, and `MainThread` takes everything back down in reverse: it restores the `WndProc`, disables the hooks, waits a moment for any in-flight calls to finish, shuts ImGui down, and frees the DLL. Being able to unload cleanly means you can rebuild and re-inject without restarting the game every time.

## Step 4: Build and inject

1. Build with **Release | x64**. Your DLL ends up in `x64\Release\FirstOverlay.dll`.
2. Launch the game (with `-dx11` if needed) and wait until you reach the main menu.
3. Inject `FirstOverlay.dll` into the game's process with your injector.

The menu should pop up straight away, with the overlay text at the edges of the screen. Press **Insert** to hide it and **End** to unload.

## If something's wrong

| What you see | Likely cause |
|---|---|
| Nothing appears at all | The game is running in DX12. Add `-dx11` to its launch options. Our hook passes DX12 frames straight through, so it won't crash, but it won't draw either. |
| "Couldn't set up the DirectX 11 hooks" | Your GPU or driver refused to create the throwaway device. Rare; update your graphics driver. |
| The game crashes on alt-tab or resolution change | `ResizeBuffers` isn't hooked, or the render target wasn't released before the resize. |
| The camera still turns while the menu is open | Many Unreal games read the mouse through **Raw Input**, which skips the window messages we block. Normal for now; one way around it comes in a later post. |
| Colors look washed out | The game uses an sRGB back buffer. It's cosmetic; leave it for now. |
| The DLL won't inject | It was built as x86 or Debug. Rebuild as **Release \| x64**. |

## Optional: check that the SDK is wired in

If you want to confirm your Dumper-7 SDK compiles in this project before the next post:

1. Copy the SDK's `CppSDK` folder into `external/` and add its folder to your include directories.
2. Set the C++ standard to **Preview - Latest**, which the SDK expects.
3. Add `SDK/Basic.cpp`, `SDK/CoreUObject_functions.cpp`, and `SDK/Engine_functions.cpp` to the project.
4. Add `#include "SDK.hpp"` to `main.cpp`, and this to the Hello World tab:

```cpp
SDK::UWorld* World = SDK::UWorld::GetWorld();
ImGui::Text("Current world: %s", World ? World->GetName().c_str() : "(none yet)");
```

If you see the map's name (it changes when you load a level), your overlay can see the game. That's the bridge to everything else.

## Next up

You now have the shell every trainer starts from: a DLL that injects, draws, takes input, and unloads cleanly. Next time, I'll use the SDK from the last post to read real game data: walking the actor list, putting a box and a name on things with world-to-screen, and doing game-thread work safely through `ProcessEvent`.
