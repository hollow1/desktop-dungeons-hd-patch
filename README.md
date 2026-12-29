# Desktop Dungeons HD

An unofficial patch for **Desktop Dungeons: Enhanced Edition** (Steam, Windows) that makes the game render at your monitor's native resolution and replaces its art with ×4 upscaled textures — everything except the app icons, the start-up splash images and the loading screen, which are left at their original size.

Vanilla Desktop Dungeons draws its whole world into an 800×600 frame and stretches that frame to fill your screen. This patch makes the game render directly at the native resolution of the window or screen, and swaps all 467 textures — the game art and the bitmap fonts alike — for ×4 versions made with the AI upscaling model 4x-UltraSharp. Layout and gameplay are unchanged — the same game, drawn sharply.

![The main menu: vanilla on the left half, HD patch on the right half](media/menu-split.png)

The same menu, alternating between vanilla and the patch:

![The full menu blinking between vanilla and HD](media/blink.gif)

A divider sweeping across the same menu — vanilla on its left, HD patch on its right:

![A slider with vanilla on the left of the divider and HD on the right](media/slider.gif)

## Close-ups at 1:1 pixels

The lower Menu panel buttons, then the title logo — vanilla above, HD patch below, at exact 1:1 pixels:

![Menu buttons at 1:1: vanilla above, HD below](media/zoom-text.png)

![The title logo at 1:1: vanilla above, HD below](media/zoom-logo.png)

The logo, alternating between the two renders:

![The title logo blinking between vanilla and HD at 1:1](media/zoom-blink.gif)

## Texture close-ups

The fragments below are cut straight from the files this patch ships. Each row shows the same fragment three ways: how vanilla looks on a 1440p screen (stretched), what the vanilla pixels actually are (×4, nearest), and what the patch ships (×4, AI-upscaled).

The gorgon — a monster portrait as it glares at you from a fight:

![Gorgon portrait: stretched vanilla, vanilla pixels, HD](media/closeup-gorgon.png)

The same portrait flipping between the stretched vanilla and the HD version:

![Gorgon portrait blinking between vanilla and HD](media/texture-blink-gorgon.gif)

Grass and tree stumps from the dark forest tileset — the ground you spend the whole game staring at:

![Dark forest tiles: stretched vanilla, vanilla pixels, HD](media/closeup-tiles.png)

The tiles flipping between vanilla and HD:

![Dark forest tiles blinking between vanilla and HD](media/texture-blink-tiles.gif)

More samples — the monsters of the first enemy sheet, and the class portraits of the human class sheet:

![Monster sheet: stretched vanilla, vanilla pixels, HD](media/closeup-monsters.png)

![Human class portraits: stretched vanilla, vanilla pixels, HD](media/closeup-classes.png)

## Requirements

- Your own copy of **Desktop Dungeons: Enhanced Edition** on Steam (Windows). The archive holds only the two patched game files.
- The exact game build the patch was made and tested with: the original `DesktopDungeons_Data/Managed/Assembly-CSharp.dll` is **3,478,016 bytes** with SHA-256 `f26a827dba236575d5539c9bd2563275f310dcec93aa540b187e01296c88de0b` (the Steam build of December 2026, Unity 4.6.4f1). With another build of the game the patch may not work.
- About 1 GB of additional free disk space: the texture file grows from 337 MB to 975 MB.

To check your build in PowerShell, run this in the game folder:

```powershell
Get-FileHash "DesktopDungeons_Data\Managed\Assembly-CSharp.dll" -Algorithm SHA256
```

## Install

Two steps:

1. **Back up.** Copy the whole game folder somewhere safe — or at least the two files this patch replaces:
   - `DesktopDungeons_Data/Managed/Assembly-CSharp.dll`
   - `DesktopDungeons_Data/resources.assets`
2. **Extract.** Close the game if it is running. Download `DesktopDungeonsHD-v1.0.zip` from the [Releases](releases) page and extract it into the game folder — the one that contains `DesktopDungeons.exe` — overwriting those two files. To find the folder in Steam: *Library → right-click Desktop Dungeons → Manage → Browse local files*. When extracting, choose the game folder itself as the destination — with Explorer's *Extract All…*, replace the suggested subfolder `DesktopDungeonsHD-v1.0` with the game folder, so that the archive's `DesktopDungeons_Data` merges with the existing one. Then start the game as usual.

Downloading the archive may trigger a warning — a browser's "not commonly downloaded" prompt, Windows SmartScreen, or an antivirus flag. That is expected for a mod: the files are unsigned because they are modified game files. The archive's SHA-256 is given on the Release page, so you can check that your copy is intact.

The short version of these steps is in `INSTALL.txt`, which is also inside the archive.

If Steam ever puts the original files back (after a game update or a file check), simply extract the archive again.

## Uninstall

- Copy the two backed-up files back into place, **or**
- let Steam repair the installation: *right-click the game → Properties → Installed Files → Verify integrity of game files*.

## What changed

- The game renders at the native resolution of the window or screen instead of stretching its 800×600 frame — in fractional-scale windows and in fullscreen, the scene is drawn at the screen's own resolution.
- A **"Size: …"** button in the Menu panel cycles through all window sizes that fit on your monitor; the largest one is marked `Max: …`. The choice is remembered and survives switching to fullscreen and back.
- All 467 textures — the game art and the bitmap fonts alike — are replaced with ×4 versions made with the AI upscaling model 4x-UltraSharp (by Kim2091), stored with mipmaps and trilinear filtering, so sprites shown smaller than their textures stay smooth instead of turning into noise. The app icons, the start-up splash images and the loading screen are left at their original size.
- Layout and gameplay are unchanged.

## Settings

- **Fullscreen Filter** (*Menu → Settings → Visuals*) decides how the scaled-down picture is smoothed: **Point** = crisp pixels, **Bilinear** = smooth blending, **Shader** = the original look (the 800×600 buffer with the game's own shader). In 1x and 2x windows the textures are shown crisply either way.
- The window size is remembered separately from the window size the unpatched game uses, so installing and removing the patch does not disturb the vanilla setting.
- Command line, mostly for testing: `-hd-scale <number>` starts with a given window scale (e.g. `-hd-scale 2.2`) without saving it, and `-hd-filter point|bilinear|shader` forces a filter for that run. The patch writes lines tagged `[HD]` to `DesktopDungeons_Data/output_log.txt`.

## Known limitations

- Custom texture packs (the `customTexture` folder) do not work in the patched game — a custom picture would be loaded at its original size while sprite coordinates are computed for the ×4 texture, so it would be sliced wrongly. Keep the option off.
- The game needs more memory: the texture file grew from 337 MB to 975 MB, and the heaviest scenes use noticeably more memory than before.
- After two tutorial events the tutorial arrow itself gets smooth (Bilinear) filtering — the game's own old code does that, and it still looks right.
- Along the edges of sprites the picture is trimmed by half an old pixel wherever sprites are smoothed; the trim keeps dark seams out of smoothed edges.
- After changing the window size or the filter inside the game, text with a shadow or an outline may keep its old scale until its panel is rebuilt.
- Saves and settings are shared with the unpatched game — the patch uses the same save files and the same settings, except the window size, which the patch stores separately.

## Credits and disclaimer

- Texture upscaling uses **4x-UltraSharp** by **Kim2091** — thank you for a model that sharpens the art without redrawing it.
- This is an unofficial fan patch. It is not affiliated with, endorsed by, or connected to the makers of Desktop Dungeons. Desktop Dungeons and all of its art belong to their owners. You need your own copy of the game; this project only distributes the two patched game files.
