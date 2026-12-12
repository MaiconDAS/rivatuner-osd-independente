# RivaTuner OSD Independente

[Português (Brasil)](README.md) · [English](README.en.md)  
**Windows** · **RTSS 7.3.7** · **Refresh 500 ms**

Compare CPU and GPU readings side by side while playing. The FPS edition adds current frame rate and 0.1% low. The profiles use RTSS sensors and require neither HWiNFO nor MSI Afterburner.

![Preview with sample readings](preview-EN.svg)

## Choose a profile

**Start with GPU1 + FPS.** You only need one file. If the overlay shows integrated graphics instead of the gaming GPU, try GPU2. RTSS adapter numbers can differ from Windows GPU numbers.

| Layout | GPU1 | GPU2 |
| --- | --- | --- |
| FPS and 0.1% low | [RTSS-FPS-EN.ovl](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-FPS-EN.ovl) | [RTSS-FPS-EN-GPU2.ovl](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-FPS-EN-GPU2.ovl) |
| No FPS | [RTSS-Compact-EN.ovl](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-Compact-EN.ovl) | [RTSS-Compact-EN-GPU2.ovl](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-Compact-EN-GPU2.ovl) |

[Download all profiles and guides as a ZIP](https://github.com/MaiconDAS/rivatuner-osd-independente/archive/refs/heads/main.zip) · [Get RTSS](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/)

## Installation

1. **Prepare RTSS.** Install RivaTuner Statistics Server with OverlayEditor. Save a copy of your current custom layout before switching.
2. **Copy the profile.** Download one file from the table. Extract the ZIP first if you used it. Place the `.ovl` in `Plugins\Client\Overlays` under the RTSS installation folder. The default path is `C:\Program Files (x86)\RivaTuner Statistics Server\Plugins\Client\Overlays`.
3. **Enable the overlay.** Turn on **Show On-Screen Display** in RTSS and check **On-Screen Display support** for the game profile. Under **Setup → Plugins**, check **OverlayEditor.dll** and click **Apply**.
4. **Load the file.** Double-click **OverlayEditor.dll**, select **Layouts → Load**, and choose the copied file. Confirm, keep RTSS running, and launch the game.
5. **Check the readings.** Enter a 3D scene. Look for changes in load and clock speed and check VRAM against the active adapter. Open **Data sources → Edit** (`Ctrl+D`) in OverlayEditor to inspect the readings before switching to GPU2.

**Optional shortcut** · Under **Setup → Plugins**, enable **HotkeyHandler.dll** and open its settings. Select **Toggle On-Screen Display**, press **Home**, and apply. This setting is local to each PC. To restore the previous layout, select it under **Layouts → Load**.

## Compatibility and troubleshooting

The original layout ran on RTSS 7.3.7 with an RTX 3060 Laptop GPU. The GPU2 source mappings have been checked against the originals but have not been tested on a second PC. Available readings vary by hardware and driver.

| Symptom | What to check |
| --- | --- |
| No overlay | Check that RTSS is running and the plugin and game profile are enabled. Try another game to isolate application restrictions. |
| Wrong adapter | Compare GPU1 and GPU2 in the same scene. GPU2 switches all five graphics readings together. Use GPU1 if RTSS lists only one adapter. |
| Missing temperature or power | Check the source with `Ctrl+D`. The layout cannot supply a sensor the driver or hardware does not expose. |
| Unexpected integrated GPU memory | Integrated graphics may share system RAM. This reading may differ from dedicated video memory. |
| FPS works but 0.1% low is missing | Allow time for samples. If PresentMon is unavailable, start benchmark statistics recording in RTSS for the fallback counter. |
| Duplicate readings | Disable duplicate overlay entries in other monitoring tools. |

## Reading the overlay

| Row | Left | Right |
| --- | --- | --- |
| TEMP | CPU temperature | GPU temperature |
| LOAD | CPU usage | GPU usage |
| CLOCK | CPU clock in GHz | GPU clock in GHz |
| PWR | CPU power in watts | GPU power in watts |
| MEM | RAM used | VRAM used |
| FPS | Current FPS | 0.1% low FPS |

The footer shows game performance. The overlay divides 1,000 by the 99.9th percentile of frame intervals in milliseconds from the RTSS PresentMon provider. If unavailable, it falls back to the native RTSS `<FR01L>` statistic, which may require starting benchmark recording. Allow enough frames to accumulate before interpreting the low.

The overlay refreshes every 500 ms. Memory values are converted from MB to GB by dividing by 1,000. The preview uses sample readings.

