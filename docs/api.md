# ECC API for other mods

Another mod can ask Extended Character Creation (ECC) to shape one of its own characters with an ECC preset code. NPV Maker is the first mod to use this.

The API comes with ECC 1.7.0 and later, on game 2.5 and 2.51. This page describes API 1.5.0, which ships with ECC 3.21.1.

API 1.1.0 (ECC 1.9.0 and later) can hold up to eight characters at once instead of four. API 1.2.0 adds `BindEntityWith`. API 1.3.0 to 1.5.0 are new in ECC 3.21.1: `CreatorOpen`, the events, mod tabs, part views, mod settings and the `ECC.Api.V3` marker module. Put code that uses them behind `ModuleExists("ECC.Api.V3")`, as the examples below do. ECC 3.0.x does not have these functions, and a script that calls them does not compile there.

## What it does

You give ECC an entity and a preset code. ECC shapes that character with the sliders in the code, the way it shapes V. The shape stays until the character despawns or you call Unbind.

ECC never does this on its own. A character is only shaped when a mod calls BindEntity. V and her doubles (the paperdoll, the mirror, cutscene doubles, the character creation preview) are not part of the API. They keep following V's own sliders.

Each bound character has its own set of values. V's sliders never change it, and it never changes V.

## Checking for ECC

The API lives in the redscript module `ECC.Api`. Put your calls behind a module check, so your mod still compiles and runs when ECC is not installed.

```swift
@if(ModuleExists("ECC.Api"))
import ECC.Api.*

@if(ModuleExists("ECC.Api"))
func ShapeNpc(npc: ref<Entity>, code: String) -> Void {
  if ECCApi.IsReady() && ECCApi.Require("1.0.0") {
    let slot: Int32 = ECCApi.BindEntity(npc, code);
    if slot < 0 {
      // see the return codes below
    };
  };
}

@if(!ModuleExists("ECC.Api"))
func ShapeNpc(npc: ref<Entity>, code: String) -> Void {}
```

### Telling ECC 2.x and 3.x apart

ECC 3.0 replaced the whole character creator, and the classes of the old in-menu tab are gone. Code that uses anything outside `ECC.Api` must check the major version with the marker module `ECC.Api.V3`, which ECC 3.x ships and 2.x does not. The marker comes with ECC 3.21.1; ECC 3.0.0 and 3.0.1 have neither the marker nor the 2.x classes.

```swift
@if(ModuleExists("ECC.Api.V3"))
func OnEccCreator() -> Void {
  // ECC 3.x: use ECC.Api only.
}

@if(ModuleExists("ECC.Api") && !ModuleExists("ECC.Api.V3"))
func OnEccCreator() -> Void {
  // ECC 2.x code.
}
```

`ModuleExists` is decided when scripts are compiled. It tells you that ECC's scripts are installed. It does not tell you that the plugin loaded, so also call `IsReady()` before you bind.

## Functions

All of them are static functions of `ECCApi`.

| Function | Result |
|---|---|
| `Version() -> String` | The API version, "1.5.0" for now. |
| `Require(version: String) -> Bool` | True when the API has the same major version as `version` and is at least that version. Accepts "1", "1.2" or "1.2.3". Anything that is not a version gives false. |
| `IsReady() -> Bool` | True when ECC is on, in edit mode, and its scripts are running. It can be false early in a session. Ask again later. |
| `Capacity() -> Int32` | How many characters can still be bound right now, from 0 to 8. Four of those seats are always yours. The other four are shared seats that count only while they are free. While the creator screen is open its background dummies (the shelf pictures) can hold up to five of the shared seats, which leaves fewer free. |
| `BindEntity(entity: ref<Entity>, presetCode: String) -> Int32` | The slot the character got (4 to 7, or 8 to 15 from the shared seats), or a negative code. |
| `BindEntityWith(entity: ref<Entity>, presetCode: String, softLimits: Bool, multiplier: Float, role: Int32) -> Int32` | The same as BindEntity, with the range settings you give (API 1.2.0). |
| `Unbind(entity: ref<Entity>) -> Int32` | 1 when the character's slot was released, 0 when it had none. |
| `CreatorOpen() -> Bool` | True while ECC's character creator or NPC editor is on screen (API 1.3.0). |
| `CreatorEventName() -> CName` | `n"ECC/Creator"`, the callback event sent when the creator opens or closes (API 1.3.0). |
| `RegisterModTab(id: CName, title: String, provider: ref<ECCModTabProvider>) -> Bool` | Adds a tab to the mod window of the creator (API 1.4.0). |
| `SetPartView(uiSlot: CName, view: CName) -> Bool` | Sets how the creator frames the tile pictures of the option your mod adds. |
| `GetCurrentCode() -> String` | V's current ECC sliders as a preset code, or an empty string when there is nothing to read. |
| `ModSettingBool(mod: CName, id: CName, fallback: Bool) -> Bool` | A setting of a mod file (API 1.5.0). |
| `ModSettingInt(mod: CName, id: CName, fallback: Int32) -> Int32` | The same as a whole number. A choice gives its index (API 1.5.0). |
| `ModSettingFloat(mod: CName, id: CName, fallback: Float) -> Float` | The same as a number (API 1.5.0). |
| `ModSettingEventName() -> CName` | `n"ECC/ModSetting"` (API 1.5.0). |
| `LookEventName() -> CName` | `n"ECC/Look"` (API 1.5.0). |
| `PresetEventName() -> CName` | `n"ECC/Preset"` (API 1.5.0). |
| `ConfirmEventName() -> CName` | `n"ECC/Confirm"` (API 1.5.0). |

### BindEntity

The entity must be a character with a body rig (a `deformations` component). It must not be the player, a PlayerPuppet, or one of V's doubles.

The preset code is the text the ECC presets page copies, starting with `ECC1:` or `ECC2:`. Both are accepted, and this build makes `ECC2:`. ECC reads only the slider values and the body from it. A code that also carries vanilla character options is fine, the options are ignored.

Binding an entity that is already bound replaces its shape in place and keeps its slot.

The first four characters get slots 4 to 7, and those four are guaranteed: nothing takes them from you. From API 1.1.0 up to four more characters get slots 8 to 15 when those slots are free. A character in slot 8 to 15 stays there until it despawns or you call Unbind, like any other. ECC never moves it out for V's copies, because V's copies have their own shared slots (at most four). You do not need to care which slot you got: the number only tells you where the character sits.

Return codes:

| Code | Meaning |
|---|---|
| 4 to 15 | It worked. This is the slot the character took: 4 to 7 for the first four characters, 8 to 15 for the next ones (API 1.1.0). |
| -1 | ECC is off, not ready yet, or not in edit mode. Try again later. |
| -2 | Not an entity, or one the API does not take (null, the player, V's doubles). |
| -3 | The text is not a usable preset code, or the code has no body. |
| -5 | The code's body does not match the character's rig. A female code on a male character, for example. |
| -6 | The entity is detaching. |
| -7 | No slot is free: the four guaranteed ones and the shared ones the API may use (four) are all taken, or already promised to binds that are not finished. |
| -8 | The character has no body rig yet. Try again in a moment. |
| -9 | The bind was lost half way. It took longer than ten seconds. |
| -10 | A group could not be defined. This should not happen. If it does, please report it. |

A negative result leaves the character as it was.

### BindEntityWith

API 1.2.0. It binds like BindEntity, with two differences.

* The range settings come from the caller: `softLimits` true keeps every slider inside its normal range, false stretches the ranges by `multiplier` (1 to 1000, a value outside that is cut to it). BindEntity uses the settings of the player's own ECC.
* The `role` is 5, the API role.

The return codes are the ones of BindEntity.

### GetCurrentCode

This returns the sliders ECC is editing for V, as a code that BindEntity accepts. In the character creation menu it is the character being made. It carries the body, the slider data version and every slider that is away from neutral. It carries no vanilla options.

It never touches the presets page.

### Creator event

API 1.3.0. ECC sends an `ECCCreatorEvent` through the game's callback system when its creator or NPC editor opens and when it closes. `IsOpen()` on the event says which. A camera or UI mod can use it to switch its own creator features off while ECC's creator is up.

```swift
@if(ModuleExists("ECC.Api.V3"))
import ECC.Api.*

@if(ModuleExists("ECC.Api.V3"))
public class MyCreatorWatch {
  public func Start() -> Void {
    GameInstance.GetCallbackSystem().RegisterCallback(ECCApi.CreatorEventName(), this, n"OnEccCreator");
  }

  private cb func OnEccCreator(evt: ref<ECCCreatorEvent>) {
    if evt.IsOpen() {
      // ECC's creator is up: stand back.
    };
  }
}
```

### Mod settings

API 1.5.0. A mod file can define settings ([mod-file.md](mod-file.md)). ECC draws them on a tab of its Settings card and keeps what the player picks. `mod` is the `id` of the file and `id` the id of the setting. The getters give the value the player set, else the default of the file, else your `fallback`. A toggle gives 0 or 1, a choice its index and a slider its value. They work outside the creator too.

```swift
@if(ModuleExists("ECC.Api.V3"))
import ECC.Api.*

@if(ModuleExists("ECC.Api.V3"))
public func MyModGlows() -> Bool {
  return ECCApi.ModSettingBool(n"my_script_mod", n"glow", true);
}
```

A Cyber Engine Tweaks script cannot import a module. It calls the same three getters on the global class `ECCModBridge`:

```lua
local glow = ECCModBridge.ModSettingBool("my_script_mod", "glow", true)
```

### Events

API 1.5.0. ECC sends these through the game's callback system, like the creator event.

| Name | Event | When it is sent |
|---|---|---|
| `ECC/ModSetting` | `ECCModSettingEvent`: `ModId()`, `SettingId()`, `Value()` | A setting changed, or a button setting was pressed. A button sends the value 1.0 and keeps nothing. |
| `ECC/Look` | `ECCLookEvent`: `UiSlot()`, `ValueName()` | A value picked for an option or its colour is on V. Randomize, undo, redo, the voice and clothing send none. |
| `ECC/Preset` | `ECCPresetEvent`: `PresetName()` | A preset was applied. Undoing it sends none. |
| `ECC/Confirm` | `ECCConfirmEvent` | The player confirmed the character, in a new game or at a mirror. This one is also sent in Classic view; the others are not. |

```swift
@if(ModuleExists("ECC.Api.V3"))
import ECC.Api.*

@if(ModuleExists("ECC.Api.V3"))
public class MyModWatch {
  public func Start() -> Void {
    GameInstance.GetCallbackSystem().RegisterCallback(ECCApi.ModSettingEventName(), this, n"OnEccSetting");
  }

  private cb func OnEccSetting(evt: ref<ECCModSettingEvent>) {
    if Equals(evt.ModId(), n"my_script_mod") && Equals(evt.SettingId(), n"glow") {
      // evt.Value() is 1.0 when the toggle is on.
    };
  }
}
```

### Mod window tab

API 1.4.0. The creator has a Mods button on its bottom bar that opens an overlay with one tab per mod. A mod adds its own tab with `ECCApi.RegisterModTab(id, title, provider)`. The provider is an object of a class that extends `ECCModTabProvider` and overrides these functions:

| Function | When ECC calls it |
|---|---|
| `Mount(slot: ref<inkCompoundWidget>) -> Bool` | The first time the tab is picked in a creator screen. Build your widgets in the slot, or move them into it. Return true when they are there. If it returns false the tab shows a short "not available" line, and ECC asks again the next time the window opens. |
| `Unmount() -> Void` | When the creator screen closes, after a successful Mount. Take your widgets out of the slot, or put them back where they were. |
| `OnShown() -> Void` | The tab was picked or the window opened on it. |
| `OnHidden() -> Void` | Another tab was picked or the window closed. |

The slot is a 1380 by 1600 canvas in the 3840 by 2160 units of the creator. A widget you add to it is placed by its anchor and margin from the top left corner. The slot is not a layout panel.

`RegisterModTab` returns false when ECC's service is not there yet, or when the id, the title or the provider is empty. A tab with the same id replaces the old one, so call it again whenever your mod starts. ECC keeps the registration for the rest of the session. The title is shown as it is: translate it yourself.

The tab shows only on the creator screen of V. The NPC editor has no Mods button. The button shows only when at least one tab is available.

```swift
@if(ModuleExists("ECC.Api.V3"))
import ECC.Api.*

@if(ModuleExists("ECC.Api.V3"))
public class MyModTab extends ECCModTabProvider {
  private let m_label: ref<inkText>;

  public func Mount(slot: ref<inkCompoundWidget>) -> Bool {
    if !IsDefined(this.m_label) {
      this.m_label = new inkText();
      this.m_label.SetName(n"myModTabLabel");
      this.m_label.SetText("Hello from my mod");
      this.m_label.SetFontFamily("base\\gameplay\\gui\\fonts\\raj\\raj.inkfontfamily");
      this.m_label.SetFontStyle(n"Medium");
      this.m_label.SetFontSize(40);
      this.m_label.SetAnchor(inkEAnchor.TopLeft);
      this.m_label.SetMargin(0.0, 0.0, 0.0, 0.0);
    };
    this.m_label.Reparent(slot);
    return true;
  }

  public func Unmount() -> Void {
    let parent: wref<inkCompoundWidget> = this.m_label.GetParentWidget() as inkCompoundWidget;
    if IsDefined(parent) {
      parent.RemoveChild(this.m_label);
    };
  }
}

@if(ModuleExists("ECC.Api.V3"))
public func MyModRegisterTab() -> Bool {
  return ECCApi.RegisterModTab(n"my_mod", "My mod", new MyModTab());
}
```

Call `MyModRegisterTab()` from your own startup code and check the result. Whether ECC's service already exists at the moment of your ScriptableService `OnLoad` was not tested, so retry from a later point when it returns false.

### Part view

`ECCApi.SetPartView(uiSlot: CName, view: CName) -> Bool`

The creator shows a picture for each choice of an option. An option that another mod adds is framed on the body part it belongs to: the head, the torso or an arm. The mod that adds the option can pick a closer or another view. A mod can also put its option on an ECC part with a mod file ([mod-file.md](mod-file.md)); such an option is framed on that part unless this call sets another view.

`uiSlot` is the `uiSlot` of your customization option. It has no effect on the options ECC already lists itself (the vanilla ones).

| View | What the picture shows |
|---|---|
| `n"head"` | The head. The default for a head option. |
| `n"torso"` | The torso from the front. The default for a body option. |
| `n"hand"` | The hand. |
| `n"back"` | The torso from behind. |
| `n"neck"` | The neck. |
| `n"arm"` | The whole left arm. The default for an arms option. |
| `n"waist"` | The waist. |
| `n"legs"` | The legs. |
| `n"feet"` | The feet. |

It returns false when ECC's service is not there yet, when `uiSlot` is empty or when the view is not one of the nine. Call it when your mod starts, like `RegisterModTab`, and retry from a later point when it returns false. It works before the creator is opened. ECC keeps the view for the rest of the session. Calling it again for the same `uiSlot` replaces the view, and pictures taken with the old view are taken again.

An ECC build that does not have `SetPartView` cannot compile a script that calls it, and `Require` cannot guard that. The `ECC.Api.V3` check does.

```swift
@if(ModuleExists("ECC.Api.V3"))
import ECC.Api.*

@if(ModuleExists("ECC.Api.V3"))
public func MyModSetViews() -> Bool {
  return ECCApi.SetPartView(n"my_back_implant", n"back");
}
```

## Lifetime

ECC saves nothing for API characters. Bind again after each spawn, for example when the character attaches to the world. Retry on -1 and -8 for a few seconds, because the plugin and the character's rig can take a moment to be ready.

When a bound character despawns, ECC frees its slot on its own. You do not have to call Unbind, but it frees the slot at once.

After a fast travel or a load, all slots are free again if the characters are gone. Bind the ones that come back.

## Limits

* Eight characters at once with API 1.1.0 (ECC 1.9.0 and later): four guaranteed, four more while shared slots are free. Older ECC versions allow four. Use `Capacity()` to see how many are free, and decide in your mod which characters get a shape.
* No clothing layer for API characters in this version. Their clothes follow the body the way they did before ECC 1.5.0.
* The body check knows four rig files: the vanilla `woman_base_deformations.rig` and `man_base_deformations.rig`, and the player copies `female_plr_deformations.rig` and `male_plr_deformations.rig` from the Unique V Body Rig framework. A character with any other rig is accepted without a body check. ECC writes a line to its log about it.
* The values are cut to the same limits as V's sliders, so the soft limit setting in ECC applies. BindEntityWith uses the limits you pass instead.
* Game 2.5 and 2.51 only.

## Log lines

ECC writes `[api]` lines to `red4ext/logs/eccnative-*.log`. A refusal is logged at most once every five seconds. The status of the plugin lists API characters with `"api":true`.

## Stability

Version 1.x keeps these signatures and the meaning of these return codes. New things are added as new functions and a higher minor version, which `Require` can check. Nothing else in ECC is public. The `ECCNative_*` functions are internal and can change in any release.
