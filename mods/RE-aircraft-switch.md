# RE notes #1 — the "model chooser" screen (workstream W1)

Live RE session 2026-12-07, Goggles 3 fw `01.00.1600` (build 38460).
Status: **lead identified, target class not yet confirmed** (one open
question at the bottom).

## UI engine facts

- The stock UI is an **Embedded Wizard** application compiled into
  `/system/lib64/libew_gls.so` (**112 MB**: ~3.4 MB `.text`, **97 MB
  `.rodata` of compressed/encrypted resources** — entropy ~8; UI label
  strings are NOT plaintext in the binary).
- EW class names survive as symbols/strings: ~20 300 `Du*` classes.
  Menu data sources follow the `DuMenuItemsDataSource*` naming; menus are
  `MxBindableAbstractMenu` objects.

## Injection technique (already proven by `menu-inject` in the parent project)

Wraps a stock menu's data source with a private vtable and adds one row:

- patch menu object slots: `Reload` (**55**), `Dismiss` (**57**),
  `Postreload` (**60**);
- data source at menu object **+`73*8`**, wrapped vtable slots:
  `Size` (**11**), `At` (**12**);
- object vtable pointers read from `libew_gls.so` **GOT slots** — offsets
  are firmware-specific (fw `0900` used `+0x6316bf0` main menu /
  `+0x6319460` "more" menu; **fw `1600` offsets must be re-derived**).

## Candidate classes for the "DJI O4 / O3" chooser (found in fw 1600 strings)

| Class | Why it matters |
|---|---|
| **`DuMenuItemsDataSourceDebugAircraftType`** (+ `_DisplayNameForIndex`, `_Size`, `__Init`, `__ReInit`, `Min`, `__Done`) | **primary lead** — a menu of aircraft types; classic Mx data source shape, directly wrappable with the technique above |
| `DuMenuItemsDataSourceHdvtModeSelector`, `DuMenuItemsDataSourceFpvModeType` | mode-of-link selectors (hdvt = the digital video link) |
| `DuDebugMenuDeviceTypeSelectorDataSource`, `DuDebugMenuDPModeSelectorDataSource` | the hidden debug menu family (device/DP type) |
| `DuMenuItemsHdvtPairStateDataSource`, `DuMenuItemsGfskPairStateDataSource`, `DuNoviceGuidanceLinkPage` | link/pairing flow (first-use screens) |

## Environment notes (fw 1600, live-verified today)

- SELinux hides stock DJI processes from the `su:s0` shell (procfs
  restriction: `ps` shows only same-domain processes; `init.svc.*`
  properties and `/proc` file data remain readable). Practical effect:
  process-level RE happens from **inside the injected UI process**
  (LD_PRELOAD), which is exactly how the mod framework already works.
- `/etc/plugins.conf` (49,580 B) is a **camera HAL plugin** config
  (dcam/frog) — NOT the model list. Red herring cleared.
- Model-name labels (e.g. "DJI O4") are not plaintext anywhere in
  `/system`; they come from the compressed EW resource block inside
  `libew_gls.so` (or from the air unit at runtime, via the link).

## CONFIRMED (2026-12-07, walked on-device): the target screen

User-visible path (goggles): **middle button → sidebar → "Status" →
"Switch" button → "Select Aircraft"**. Complete class map (fw 1600):

| Step | EW class |
|---|---|
| sidebar | `DuThemedControlsMainMenu` (known from `menu-inject`) |
| Status menu | `DuStatusMenuStatusMenu` + `DuStatusMenuStatusMenuDataSource` |
| "Switch" button | `DuStatusMenuUavSwitchButton` |
| Select Aircraft screen | `DuStatusMenuUavSwitchMenu` |
| aircraft tile list | `DuStatusMenuUavSwitchItemMenuDataSource` + `DuStatusMenuUavSwitchItemProvider`, items are `DuStatusMenuUavSwitchRadioGroupMenuItem` / `DuStatusMenuUavSwitchIndexedImageMenuItem` |
| model assets | `UavWm162UavSwitchWM162` (O3-era), `UavWa233UavSwitchWA233` (O4-era) — per-model tiles |
| selection handler | `DeviceSYSModeAircraftType__OnSetValue` (value binding family: `OnGetValue`, `Update_Value`, `ValueGetSlot`) |
| result screens | `DuStatusMenuUavSwitchSucceed` / `UavSwitchFailure` / `UavSwitchOnGoing`, pairing dialogs via `DuStatusMenuUavSwitchDataSource_ConfirmPairingF1Switching` / `HidePairingF1Dialog` |

## Implementation spec for W1 (ready for the UI agent)

> Wrap the **`DuStatusMenuUavSwitchItemMenuDataSource`** data source of the
> `DuStatusMenuUavSwitchMenu` object with the menu-inject technique (private
> vtable, `Size` slot 11 / `At` slot 12; patch `Reload`/`Dismiss`/`Postreload`
> on the menu object as needed) and append one item — "ANALOG" — rendered as
> a native `UavSwitchRadioGroupMenuItem`-style row (text-only first cut is
> fine; reuse an existing tile asset later). Its selection must NOT call
> `DeviceSYSModeAircraftType__OnSetValue`; instead write `analog` to
> `menu.cmd` (existing IPC) so the already-built analog overlay takes over.
>
> Open implementation details:
> 1. **fw `1600` GOT offsets** must be derived (fw `0900` used
>    `+0x6316bf0`/`+0x6319460` for the main menu; the UavSwitch menu object
>    slots differ — derive from the local 112 MB `libew_gls.so` copy or dump
>    at runtime from the injected UI process).
> 2. The data-source-to-menu object offset for `UavSwitchMenu` (the
>    main-menu recipe used `+73*8`) — derive from the class layout.
> 3. Keep it build-gated on `ro.build.version.incremental` like
>    `menu-inject` does.
