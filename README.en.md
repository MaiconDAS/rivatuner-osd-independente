# RivaTuner OSD Independente

[Português (Brasil)](README.md) · [English](README.en.md)

A compact, standalone overlay for RivaTuner Statistics Server (RTSS). Compare CPU and GPU readings side by side and track frame drops in game. No HWiNFO or MSI Afterburner required.

![Sample overlay with CPU, GPU and frame rate](preview-EN.svg)

**[Download the English overlay with FPS](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-FPS-EN.ovl)** · [Download without FPS](https://github.com/MaiconDAS/rivatuner-osd-independente/raw/refs/heads/main/RTSS-Compact-EN.ovl)

## Installation

1. Download either `.ovl` file. If GitHub displays the file contents, choose **Download raw file**.
2. Copy it to `C:\Program Files (x86)\RivaTuner Statistics Server\Plugins\Client\Overlays`.
3. In RTSS, enable **Show On-Screen Display**. Go to **Setup → Plugins**, check **OverlayEditor.dll**, then click **Apply**.
4. Double-click **OverlayEditor.dll**. Choose **Layouts → Load**, select the downloaded file, and launch your game.

To toggle the overlay with **Home**, enable **HotkeyHandler.dll** in the same tab. Open its settings, select **Toggle On-Screen Display**, press **Home**, then apply. This shortcut is saved locally by RTSS.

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

## Compatibility

Tested with RTSS 7.3.7. Sensor availability varies by hardware and driver. On multi-GPU systems, check that **GPU1** in **Data sources** is the GPU running the game. Check the corresponding source if a field is blank. Fan speeds are not included.

RTSS and its plugins are distributed separately.
