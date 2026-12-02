---
title: "Adding Your First Features: God Mode, Infinite Ammo, Speed, and No-Clip from an Unreal Engine SDK"
date: 2026-12-02 08:00:00 -0800
categories: [Guides, Game Reversing]
tags: [unreal-engine, dumper-7, imgui, minhook, cpp, dll, single-player]
description: Step three. Use the Dumper-7 SDK to add player features to the ImGui overlay (god mode, infinite health, ammo and stamina, speed, super jump, infinite jump, and hold-to-fly no-clip) and run them safely on the game thread.
---

So far in this series:

1. [From SDK Dump to Trainer](/posts/unreal-sdk-to-trainer/) explained why Unreal Engine games expose their own internals, and how Dumper-7 turns them into a C++ SDK.
2. [Getting Your First Overlay Up In-Game](/posts/first-imgui-overlay/) built a DX11 ImGui menu that injects, draws, and unloads cleanly.

Now we put them together. This post adds a **Player** tab with the classic single-player features:

- **God mode**, **infinite health**, **infinite ammo**, and **infinite stamina**
- **Speed**, **super jump**, and **infinite jump**
- **No-clip** while you hold a key

There's no ESP yet. Everything here is reading and writing your *own* character, which is the easiest place to start.

> Same rule as before: **single-player games you own, no anti-cheat, offline.** These features change how a game plays. In an online game, they ruin it for other people and get you banned.
{: .prompt-warning }

## Two kinds of features

Before touching code, it helps to know there are two kinds of feature, and they come from different places in the SDK.

**Engine features work in almost every Unreal game.** Movement, jumping, collision, and the basic "can this actor be damaged" flag live in Unreal's own classes (`AActor`, `ACharacter`, `UCharacterMovementComponent`). Every game that uses the standard character inherits them, so the same code works across games. Speed, super jump, infinite jump, no-clip, and the engine-level god mode are all this kind.

**Game features are different in every game.** Health, ammo, and stamina aren't engine concepts. Each developer stores them their own way, under their own names, in their own classes. You find them in your SDK's `<Game>_classes.hpp`, and the code changes from game to game. I'll show how to find them and the three shapes they usually come in.

## Step 1: Wire in the SDK

If you did the optional step at the end of the overlay post, you can skip this.

1. Copy your Dumper-7 `CppSDK` folder into `external/`, and add `$(ProjectDir)external\CppSDK` to your include directories.
2. Set the C++ standard to **Preview - Latest** (C/C++ → Language).
3. Add `SDK/Basic.cpp`, `SDK/CoreUObject_functions.cpp`, and `SDK/Engine_functions.cpp` to the project. Later, when you call your game's own functions, also add `SDK/<Game>_functions.cpp`.
4. Add `#include "SDK.hpp"` near the top of `main.cpp`.

If the build throws thousands of `static_assert` errors, the dump itself is off. Re-dump, or try another game for now.

## Step 2: Run features on the game thread

Here's the most important idea in this post.

Our overlay runs inside `Present`, which is called on the **render thread**. Reading game values from there is mostly fine. **Writing** them, and especially calling game functions, from the render thread is how you get random crashes. The game thread could be changing the same object at the same moment. Some writes also fire callbacks (like `OnRep` functions) that expect to run on the game thread.

The fix is to hook **`ProcessEvent`**, the function Unreal uses to call every reflected `UFunction`. It's called constantly, and almost always from the game thread. If we do our work inside it, our writes happen on the same thread as the game's own code.

`ProcessEvent` runs thousands of times per frame, though, and we only want our features to run **once per frame**. So `Present` bumps a frame counter, and `ProcessEvent` runs our features the first time it sees a new number.

Add these near the top of `main.cpp`:

```cpp
static std::atomic<uint64_t> gFrame = 0;          // bumped once per Present
static std::atomic<bool>     gFeaturesRestored = false;

using ProcessEvent_t = void(__fastcall*)(SDK::UObject*, SDK::UFunction*, void*);
static ProcessEvent_t oProcessEvent = nullptr;

namespace Features { void Tick(bool forceOff); }
```

Then the hook itself:

```cpp
static void __fastcall hkProcessEvent(SDK::UObject* object, SDK::UFunction* function, void* params)
{
    oProcessEvent(object, function, params);   // let the game do its thing first

    static uint64_t lastFrame = 0;
    static thread_local bool inFeatures = false;   // our features call ProcessEvent too
    if (inFeatures)
        return;

    if (gUnload)   // unloading: put the game back the way we found it, once
    {
        if (!gFeaturesRestored)
        {
            inFeatures = true;
            Features::Tick(true);
            inFeatures = false;
            gFeaturesRestored = true;
        }
        return;
    }

    uint64_t frame = gFrame.load();
    if (frame == lastFrame)
        return;
    lastFrame = frame;

    inFeatures = true;
    Features::Tick(false);
    inFeatures = false;
}
```

The `inFeatures` guard matters. When our features call a game function like `SetMovementMode`, that call goes through `ProcessEvent` too, which re-enters our hook. Without the guard, we'd recurse.

### Hooking it

`ProcessEvent` is a virtual function on `UObject`, so any object's vtable has it. Dumper-7 already found its slot and saved it as `SDK::Offsets::ProcessEventIdx`. In `MainThread`, right after the two DirectX `MH_CreateHook` calls:

```cpp
SDK::UObject* anyObject = SDK::UObject::GObjects->GetByIndex(0);
void** vtable = *reinterpret_cast<void***>(anyObject);
MH_CreateHook(vtable[SDK::Offsets::ProcessEventIdx],
              reinterpret_cast<void*>(&hkProcessEvent),
              reinterpret_cast<void**>(&oProcessEvent));
```

`MH_EnableHook(MH_ALL_HOOKS)` already enables everything, so nothing else changes there.

> If you injected and the game immediately crashes, check the ProcessEvent index in your dump. A suspiciously low index (under `0x30` or so) usually means the dumper picked the wrong vtable slot. Every SDK function call will then land somewhere random.
{: .prompt-tip }

### Two small changes to code you already have

In `hkPresent`, add one line right before `return oPresent(...)` at the bottom:

```cpp
    ++gFrame;
```

In `MainThread`, after the `while (!gUnload)` loop and before tearing anything down, give the game thread a moment to turn everything off:

```cpp
    for (int i = 0; i < 40 && !gFeaturesRestored; ++i)   // up to ~2 seconds
        Sleep(50);
```

Now, when you press the unload key, your character goes back to normal speed, collision comes back on, and so on, *before* the DLL disappears. Without this, unloading mid-no-clip would leave you floating through walls with no way back.

## Step 3: Settings

Extend the `Settings` namespace from the overlay post:

```cpp
namespace Settings
{
    // ...MenuKey, UnloadKey and the overlay toggles from last time...

    bool  GodMode         = false;
    bool  InfiniteHealth  = false;
    bool  InfiniteAmmo    = false;
    bool  InfiniteStamina = false;

    bool  SpeedHack       = false;
    float SpeedMult       = 2.0f;
    bool  SuperJump       = false;
    float JumpMult        = 2.0f;
    bool  InfiniteJump    = false;

    bool  NoClip          = false;
    int   NoClipKey       = 'V';
    float NoClipSpeed     = 3000.0f;
}
```

## Step 4: Finding your character

Every feature starts with the same question: *which actor is me?* This is the pointer walk from the first post, wrapped in a function:

```cpp
static SDK::ACharacter* GetLocalCharacter()
{
    SDK::UWorld* world = SDK::UWorld::GetWorld();
    if (!world || !world->OwningGameInstance)
        return nullptr;

    auto& localPlayers = world->OwningGameInstance->LocalPlayers;
    if (localPlayers.Num() == 0 || !localPlayers[0])
        return nullptr;

    SDK::APlayerController* pc = localPlayers[0]->PlayerController;
    if (!pc || !pc->AcknowledgedPawn)
        return nullptr;

    SDK::APawn* pawn = pc->AcknowledgedPawn;
    if (!pawn->IsA(SDK::ACharacter::StaticClass()))   // vehicles, spectators, menus...
        return nullptr;

    return static_cast<SDK::ACharacter*>(pawn);
}
```

Every link can be null: on the main menu, during loading screens, while you're dead, or in a cutscene. So we check each one and do nothing if we're not in-game.

## Step 5: The features

### The one pattern to remember

The biggest beginner mistake is writing values every frame **whether or not the feature is on**. Say you set walk speed to "normal" every frame while speed hack is off. The game's own sprint, crouch, and slow effects all stop working, because you keep overwriting them.

So every feature follows the same rule: **write while it's on, put the original back once when it's turned off, and otherwise leave the value alone.** A tiny helper keeps that tidy:

```cpp
// Runs `apply` every tick while `on` is true, and `restore` once when it turns off.
template <typename Apply, typename Restore>
static void Toggle(bool on, bool& active, Apply apply, Restore restore)
{
    if (on)
    {
        apply();
        active = true;
    }
    else if (active)
    {
        restore();
        active = false;
    }
}
```

To restore something, you need to know what it was. So the first time we see a character, we save its original values:

```cpp
struct Originals
{
    bool  CanBeDamaged;
    float MaxWalkSpeed;
    float JumpZVelocity;
    int32 JumpMaxCount;
    float MaxFlySpeed;
    float BrakingDecelerationFlying;
};
```

### The engine features

Here's the whole `Features` namespace for everything that works across Unreal games:

```cpp
namespace Features
{
    static SDK::ACharacter* gOwner = nullptr;   // the character the originals belong to
    static Originals gOrig{};

    static bool godActive = false, speedActive = false, jumpActive = false;
    static bool infJumpActive = false, noclipActive = false;

    static void SaveOriginals(SDK::ACharacter* me)
    {
        SDK::UCharacterMovementComponent* move = me->CharacterMovement;
        gOrig.CanBeDamaged              = me->bCanBeDamaged;
        gOrig.MaxWalkSpeed              = move->MaxWalkSpeed;
        gOrig.JumpZVelocity             = move->JumpZVelocity;
        gOrig.JumpMaxCount              = me->JumpMaxCount;
        gOrig.MaxFlySpeed               = move->MaxFlySpeed;
        gOrig.BrakingDecelerationFlying = move->BrakingDecelerationFlying;

        // A new character (respawn, new level) starts clean
        godActive = speedActive = jumpActive = infJumpActive = noclipActive = false;
        gOwner = me;
    }

    void Tick(bool forceOff)
    {
        SDK::ACharacter* me = GetLocalCharacter();
        if (!me || !me->CharacterMovement)
            return;
        SDK::UCharacterMovementComponent* move = me->CharacterMovement;

        if (me != gOwner)
            SaveOriginals(me);

        // --- God mode (engine level) ---
        Toggle(!forceOff && Settings::GodMode, godActive,
            [&] { me->bCanBeDamaged = false; },
            [&] { me->bCanBeDamaged = gOrig.CanBeDamaged; });

        // --- Speed ---
        Toggle(!forceOff && Settings::SpeedHack, speedActive,
            [&] { move->MaxWalkSpeed = gOrig.MaxWalkSpeed * Settings::SpeedMult; },
            [&] { move->MaxWalkSpeed = gOrig.MaxWalkSpeed; });

        // --- Super jump ---
        Toggle(!forceOff && Settings::SuperJump, jumpActive,
            [&] { move->JumpZVelocity = gOrig.JumpZVelocity * Settings::JumpMult; },
            [&] { move->JumpZVelocity = gOrig.JumpZVelocity; });

        // --- Infinite jump (jump again in mid-air) ---
        Toggle(!forceOff && Settings::InfiniteJump, infJumpActive,
            [&] { me->JumpMaxCount = 9999; },
            [&] { me->JumpMaxCount = gOrig.JumpMaxCount; });

        // --- No-clip (only while the key is held) ---
        bool noclipHeld = !forceOff && Settings::NoClip &&
                          (GetAsyncKeyState(Settings::NoClipKey) & 0x8000);
        Toggle(noclipHeld, noclipActive,
            [&]
            {
                if (!noclipActive)   // first frame: turn collision off and start flying
                {
                    me->SetActorEnableCollision(false);
                    move->SetMovementMode(SDK::EMovementMode::MOVE_Flying, 0);
                }
                move->MaxFlySpeed = Settings::NoClipSpeed;
                move->BrakingDecelerationFlying = Settings::NoClipSpeed * 4.0f;   // stop fast when you let go

                if (GetAsyncKeyState(VK_SPACE) & 0x8000)
                    me->AddMovementInput(SDK::FVector(0, 0, 1), 1.0f, true);
                if (GetAsyncKeyState(VK_LCONTROL) & 0x8000)
                    me->AddMovementInput(SDK::FVector(0, 0, -1), 1.0f, true);
            },
            [&]
            {
                me->SetActorEnableCollision(true);
                move->MaxFlySpeed = gOrig.MaxFlySpeed;
                move->BrakingDecelerationFlying = gOrig.BrakingDecelerationFlying;
                move->SetMovementMode(SDK::EMovementMode::MOVE_Falling, 0);   // drop to the ground
            });

        // --- Game-specific features: see below ---
    }
}
```

Here's what each one is actually doing.

**God mode** uses `AActor::bCanBeDamaged`. Unreal's standard damage path checks it before applying damage, so turning it off makes the engine ignore incoming hits. It's the closest thing to a universal god mode. It doesn't work in every game: plenty of games handle damage their own way and never check this flag. That's what infinite health is for.

**Speed** and **super jump** scale `MaxWalkSpeed` and `JumpZVelocity` on the character's movement component. They multiply the *saved original*, never the current value. Multiplying the current value every frame would grow it exponentially, and you'd be across the map in a second.

**Infinite jump** raises `JumpMaxCount`, the engine's own "how many jumps before landing" setting. That's how double-jump works in Unreal games, so we're just turning it up.

**No-clip** does three things while you hold the key:

1. It turns off the character's collision, so you pass through walls.
2. It switches the movement mode to **flying**, so gravity stops pulling you down and WASD moves you freely.
3. It pushes you up or down with Space and Left Ctrl.

When you let go, it turns collision back on and switches to **falling**, so you drop to the ground instead of hovering. Hold-to-activate is deliberate: no-clip is the feature most likely to leave you stuck inside a wall, and letting go of a key is a fast way out.

Notice what *isn't* there: no offsets and no memory addresses. `MaxWalkSpeed`, `SetMovementMode`, and the rest are the SDK's names for the engine's own fields and functions. If you're curious, open `Engine_classes.hpp` and search for `class UCharacterMovementComponent`. Everything used above is listed there with its offset, and dozens of other settings worth experimenting with sit right next to it.

## Step 6: Game-specific features

Health, ammo, and stamina are where you have to read your game's SDK. Here's the process.

### Find out which class you are

Your character is almost never a plain `ACharacter`. It's the game's own class, usually a Blueprint like `BP_PlayerCharacter_C` built on a C++ class like `AMyGameCharacter`. Add this to the Hello World tab to see what you are:

```cpp
if (SDK::ACharacter* me = GetLocalCharacter())
    ImGui::Text("My class: %s", me->Class->GetName().c_str());
```

Then open `<Game>_classes.hpp` and search for that class name.

### Search for the obvious words

Inside your class and its parents, search for `Health`, `HP`, `Ammo`, `Clip`, `Magazine`, `Stamina`, `Energy`, `Oxygen`, and the like. Then check what type the match is. A `float` or `int32` is the value itself. A pointer to something like `UHealthComponent` means the value lives in that component, so search that class next.

The dump's member comments (like `// 0x0560(0x0004)`) show each field's offset and size, which also helps you tell a `Health` field from a `HealthRegenRate`.

### The three shapes it comes in

Nearly every game I've looked at uses one of these. The class and field names below are **examples only**. Use whatever your dump shows.

**1. A plain field on the character.** The easy case:

```cpp
// Example names: use your game's
if (me->IsA(SDK::AMyGameCharacter::StaticClass()))
{
    auto* hero = static_cast<SDK::AMyGameCharacter*>(me);
    if (Settings::InfiniteHealth)  hero->Health  = hero->MaxHealth;
    if (Settings::InfiniteStamina) hero->Stamina = hero->MaxStamina;
}
```

Notice this *refills to max* instead of writing a huge number. A health bar asked to show 999,999 of 100 can break the UI, and a game that clamps health might treat a weird value as a bug and kill you.

**2. A component.** The value lives on a separate object the character owns, like a health component, or ammo on the equipped weapon:

```cpp
// Example names: use your game's
if (hero->HealthComponent && Settings::InfiniteHealth)
    hero->HealthComponent->CurrentHealth = hero->HealthComponent->MaxHealth;

if (hero->CurrentWeapon && Settings::InfiniteAmmo)
    hero->CurrentWeapon->AmmoInClip = hero->CurrentWeapon->ClipSize;
```

Every pointer in the chain can be null (no weapon equipped, between weapon swaps), so check each one.

**3. The Gameplay Ability System (GAS).** Many newer games, especially anything built on Epic's Lyra sample, store health and stamina as *attributes* owned by an `AbilitySystemComponent`. Each attribute has a base value and a current value that the game recalculates. Writing the float directly often gets overwritten on the next update. The reliable way is to go through the attribute system's own functions. That's a post of its own. If your search for `Health` lands in a class with `AttributeSet` in its name, this is what you're dealing with.

### Prefer the game's own functions

If your search turns up functions like `SetHealth`, `Heal`, `AddAmmo`, or `RefillStamina`, use them over writing the field. They're in the SDK's `_functions.cpp`, called through `ProcessEvent` just like `SetMovementMode`. The game's own function updates the health bar, plays the right effects, and fires any callbacks the game expects. A raw write skips all of that. Sometimes that just looks wrong, and sometimes the game "fixes" your value a frame later.

### Then put them in the menu

Add each game-specific feature under the `// --- Game-specific features ---` comment in `Features::Tick`, following the same pattern: write while on, and restore if it makes sense. (Refills usually don't need restoring. Turning off infinite ammo just means you stop refilling.)

## Step 7: The Player tab

Add a new tab to `DrawMenu`, between Hello World and Misc. It reuses the `KeybindRow` helper from the overlay post for the no-clip key:

```cpp
if (ImGui::BeginTabItem("Player"))
{
    ImGui::SeparatorText("Survival");
    ImGui::Checkbox("God mode", &Settings::GodMode);
    ImGui::Checkbox("Infinite health", &Settings::InfiniteHealth);
    ImGui::Checkbox("Infinite ammo", &Settings::InfiniteAmmo);
    ImGui::Checkbox("Infinite stamina", &Settings::InfiniteStamina);

    ImGui::SeparatorText("Movement");
    ImGui::Checkbox("Speed", &Settings::SpeedHack);
    ImGui::SameLine(140);
    ImGui::SetNextItemWidth(200);
    ImGui::SliderFloat("##speed", &Settings::SpeedMult, 1.0f, 10.0f, "%.1fx");

    ImGui::Checkbox("Super jump", &Settings::SuperJump);
    ImGui::SameLine(140);
    ImGui::SetNextItemWidth(200);
    ImGui::SliderFloat("##jump", &Settings::JumpMult, 1.0f, 10.0f, "%.1fx");

    ImGui::Checkbox("Infinite jump", &Settings::InfiniteJump);

    ImGui::SeparatorText("No-clip");
    ImGui::Checkbox("Enable (hold key)", &Settings::NoClip);
    KeybindRow("No-clip key", &Settings::NoClipKey);
    ImGui::SetNextItemWidth(200);
    ImGui::SliderFloat("Fly speed", &Settings::NoClipSpeed, 500.0f, 10000.0f, "%.0f");
    ImGui::TextDisabled("Space = up, Left Ctrl = down");

    ImGui::EndTabItem();
}
```

The menu only writes to `Settings`. It never touches the game directly. The game thread reads those settings in `Features::Tick` and does the actual work. Keeping UI and game work on separate sides like this is what keeps it stable.

## Testing it

Build (Release | x64), inject at the main menu, load into the game, then:

1. **Speed:** turn it on at 2x and walk. Then sprint, if the game has it, and turn speed off again. Sprint should still work normally afterwards. That proves the restore pattern is working.
2. **Super jump and infinite jump:** jump, then spam jump in mid-air.
3. **No-clip:** walk up to a wall, hold V, and fly through it. Let go on the other side, and you should drop to the floor.
4. **God mode:** find something that hurts you. If you still take damage, your game uses its own damage system, so move on to infinite health.
5. **Unload with End.** Speed, jump, and collision should all snap back to normal before the menu disappears.

## If something's wrong

| What you see | Likely cause |
|---|---|
| Crash the moment you inject | The ProcessEvent index is wrong. Check it in your dump (see the tip above). |
| Nothing happens when you tick a box | `GetLocalCharacter()` is returning null. Your pawn may not be an `ACharacter` (a vehicle, a custom pawn), or you're still in a menu. Print each step of the chain in the Hello World tab to find where it stops. |
| Speed or jump does nothing | The game drives movement itself, setting `MaxWalkSpeed` every frame from its own stats, or doesn't use `UCharacterMovementComponent` at all. Look for the game's own speed field or stat. |
| God mode does nothing | The game doesn't use the engine's damage path. Use the game-specific infinite health instead. |
| You fall through the floor after no-clip | You released the key while inside geometry. Hold it again, fly out, and let go somewhere open. |
| Health refills but the bar doesn't move | The UI updates through a function or event your write skipped. Look for the game's own `SetHealth`/`Heal`-style function. |

## Next up

You now have the full loop: find a value in the SDK, change it safely on the game thread, and put it back cleanly. Next, I'll turn outward: walking the level's actor list and using world-to-screen to draw boxes, names, and distances on enemies and items.
