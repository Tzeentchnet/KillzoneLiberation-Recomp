# Graphics and input configuration

Full reference for the Windows and macOS native graphics dialogs, the
controller remapper, the shared INI format, and the experimental twin-stick
scheme. See the [README](../README.md#configuration-and-controls) for the
quick-start version.

## Platform defaults

| Platform | Default renderer and quality | Settings location | Disc selection |
|---|---|---|---|
| Windows 10/11 x64 | D3D12, Manual, 2x | Beside `kzl.exe` | Set `PSP_ISO` |
| Apple Silicon macOS | Vulkan through MoltenVK, Automatic | `~/Library/Application Support/KZLRecomp/` | Native picker or `PSP_ISO` |

## Graphics dialog

The native graphics dialog exposes:

- **Quality:** Automatic or Manual on macOS; Windows uses Manual.
- **Renderer:** Automatic, D3D12 hardware, Vulkan, or software reference.
- **Internal resolution:** 1x through 8x on D3D12 and Vulkan.
- **Texture upscaling:** Off or 2x through 5x xBRZ on hardware renderers.
- **Anti-aliasing:** Off or SMAA 1x High on D3D12 and Vulkan.
- **D3D12 shading:** Balanced variable-rate shading or full-resolution
  shading.
- **Fullscreen:** F11 toggles fullscreen on D3D12 and Vulkan.
  Control-Command-F is also supported on macOS.

D3D12 and Vulkan scale their 512x272 logical offscreen GE target before
presenting to the desktop swapchain. On Apple Silicon, Vulkan runs through
MoltenVK and is presented by Metal. The level and player in the first mission
have been checked with this path; the rest of the game has not been fully
validated. Setting `SR_GPU=sw` selects the software GE reference renderer.

| Renderer | Internal GE resolution | Texture scaling | Anti-aliasing | Role |
|---|---|---|---|---|
| D3D12 | 1x-8x | 1x-5x xBRZ | SMAA 1x High | Recommended Windows renderer |
| Vulkan | 1x-8x | 1x-5x xBRZ | SMAA 1x High | Windows option; production Metal-backed renderer on Apple Silicon |
| Software | Native PSP resolution | None | None | Pixel-exact reference baseline |

### Automatic Apple quality

Automatic quality is deterministic rather than a launch-time benchmark. It
uses the Vulkan device name, image-size limits, SMAA format support, and the
Retina drawable size. Manual resolution, texture, and anti-aliasing values
remain in `graphics.ini` and apply again when Manual is selected.

| Detected Apple GPU | Starting internal resolution |
|---|---:|
| M1/M2 | 2x |
| M1/M2 Pro, Max, or Ultra | 3x |
| M3/M4 | 3x |
| M3/M4 Pro, Max, or Ultra | 4x |
| M5 | 4x with SMAA when supported |
| Unknown/future device | Conservative 2x |

The selected scale is reduced when the current drawable cannot show the
additional detail or the Vulkan image limit is lower. Automatic mode keeps
xBRZ off because measured texture warm-up cost is not yet inside the pacing
budget. SMAA is currently selected automatically only for the measured M5
profile; it remains available manually on every capable Vulkan device. The
runtime logs the profile and exact reason at launch. Selecting the software
reference renderer resolves Automatic quality to native 1x without SMAA or
texture scaling.

Vulkan pipeline compilation is cached automatically in
`cache/vulkan-pipelines.bin` below the settings directory. The runtime rejects
incompatible or corrupt files using device, driver, Vulkan UUID, shader, and
cache-schema keys, then rebuilds and atomically replaces them. This cache does
not change graphics output or Manual settings.

At 2x and higher, Vulkan also uses a capability-checked nearest GPU blit to
expand logical framebuffer uploads. This preserves the exact replicated
pixels while avoiding scale-squared host transfer traffic.

### Highest-quality 4K path

For the highest-quality 4K path, select D3D12, 8x internal resolution
(3840x2176), 3x or 4x xBRZ, and **Full resolution (best quality)** shading.
Press **F11** in either hardware renderer to toggle borderless desktop
fullscreen. Presentation preserves the PSP aspect ratio rather than stretching
3840x2176 to 3840x2160.

### Texture scaling and shading details

xBRZ scales decoded game textures before hardware upload. It deliberately does
not scale framebuffer or render-target textures, and higher factors can use
substantially more GPU memory. Texture scaling reduces source-texture
pixelation but cannot create detail absent from the PSP assets. D3D12 keeps
framebuffer effects on the selected physical internal-resolution grid while
retaining PSP-unit wrap, clamp, and alias offsets, matching PPSSPP's separation
of logical framebuffer dimensions from scaled render dimensions. D3D12's
**Balanced** mode uses variable-rate shading on supported GPUs; **Full
resolution** shades every internal-resolution fragment.
`SR_D3D12_VRS=0` remains available as an environment override that forces
full-rate shading.

New macOS configurations default to Automatic quality. Existing
`graphics.ini` files without `quality` migrate to Manual and are not changed.
Set `internal_resolution = 1` in `graphics.ini`, or launch with
`SR_VK_SCALE=1`, and set `quality = manual` to select native resolution.
Set the value to `2`, `3`, or `4` for higher manual internal resolutions; F11
can make the extra detail easier to see.

On an Apple M5, a normally paced first-mission test with texture scaling off
measured game presentations over a 1,300-presentation interval:

| Internal resolution | Visible rendered size | Game presentations/s |
|---|---:|---:|
| 2x | 960x544 | 30.312 |
| 3x | 1440x816 | 29.979 |
| 4x | 1920x1088 | 29.843 |

These are averages from one route, not a whole-game guarantee. The 3x and 4x
results are close to nominal 30 FPS but remain below 30 FPS exactly. The PSP
vblank is paced at approximately 59.94 Hz, so a game presenting every other
vblank normally runs near 29.97 FPS. Performance and visual correctness in
other scenes and on other hardware remain unverified.

## Input defaults

The rebinding/analog configuration is portable. On Windows it is created
beside `kzl.exe`; on macOS it is stored under
`~/Library/Application Support/KZLRecomp/`. The default PC
scheme uses WASD for the analog stick, arrow keys for the D-pad, left mouse to
fire, right mouse to aim, middle mouse to reload, Space for Cross/interact, G
for grenades, and Q/E for the shoulder buttons. SDL-compatible gamepads are
mapped automatically and can be used at the same time.

Detailed binding names, keyboard/mouse controls, and runtime environment
settings are documented in
[external/psp-recomp/README.md](../external/psp-recomp/README.md).

## Controller remapper

On Windows, open the native controller remapper directly with:

```powershell
out\build\clang-cl\kzl.exe --configure-input
```

On macOS, use the native controller window or edit
`~/Library/Application Support/KZLRecomp/input.ini`; valid changes hot-reload
while the game is running.

Each PSP action accepts up to four comma-separated gamepad inputs. Use `none`
to clear an action. For example:

```ini
gamepad.r = left_trigger
gamepad.square = west, right_trigger
```

The remapper can run in a second process while the game is running. **Save**
writes `input.ini` and hot-reloads valid changes into the game within
approximately 250 ms. The window stays open after saving so controls can be
adjusted repeatedly; select **Close** when finished. Invalid changes are
reported in the runtime log while the last valid setup remains active.

## Twin-stick controller scheme

Twin-stick controls are on by default and still experimental. They act only
while a controller is connected; playing with keyboard and mouse alone is
unchanged. For the PSP's own control scheme, clear **Enable experimental
twin-stick controls** in the remapper or set:

```ini
twin_stick.enabled = false
```

The mode starts with this tested, editable preset:

| Input | Action |
|---|---|
| Left stick | Movement, synthesized through the PSP D-pad path |
| Right stick | On-foot facing/aim before the original target and auto-aim correction |
| LB | PSP L / strafe |
| LT | PSP R / aim |
| RT or West face button | PSP Square / fire |
| D-pad | PSP D-pad and menu navigation |

Horizontal and vertical right-stick reversal are independent remapper options;
the preset uses normal horizontal and reversed vertical aim. Clearing the
checkbox returns LB, LT, RB, RT, and the aim directions to the standard
controls; checking it loads the preset again. Centering the right stick
restores the game's original facing behavior.

An `input.ini` that an older version wrote and nobody changed switches to
twin-stick the next time the game starts. A customized file is left as it is:
check the box to turn twin-stick on there.

The temporary hidden movement profile is applied only while a controller is
connected and is restored on disconnect. The runtime takes it out of the
profile the game saves, so saves keep the standard controls. The native
right-stick facing hook currently targets on-foot control; other gameplay
contexts retain their original aim behavior.

## Menu and content notes

The original infrastructure-mode servers are gone. Selecting **Downloads**
therefore shows an unavailable-service notice and returns to the menu instead
of handing control to the unsupported PSP bootloader downloader. User-supplied
Chapter 5 data remains supported through the mapped `ms0:` game-data folder.
The retired **KILLZONE.COM** main-menu button is non-selectable.
