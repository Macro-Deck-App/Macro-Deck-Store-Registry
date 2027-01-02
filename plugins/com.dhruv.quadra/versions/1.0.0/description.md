<p align="center">
  <img src="assets/banner.svg" alt="Quadra — System Resource Monitor" width="900">
</p>

<p align="center"><strong>See which Windows apps are using your system resources.</strong></p>

<p align="center">
  <a href="https://macro-deck.app/store/com.dhruv.quadra"><img alt="Open in the Macro Deck Store" src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png" height="56"></a>
</p>

<p align="center">
  <a href="https://docs.macro-deck.app/"><img alt="Macro Deck 3.1.3 or newer" src="https://img.shields.io/badge/Macro%20Deck-3.1.3%2B-38bdf8"></a>
  <a href="https://dotnet.microsoft.com/"><img alt=".NET 10" src="https://img.shields.io/badge/.NET-10-512bd4"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-4ade80"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/platform-Windows%20x64-64748b">
</p>

Quadra is a live system resource widget for Macro Deck. It finds the four busiest Windows application groups and shows their CPU use, memory, icons, and relative resource share at a glance.

## Features

- Automatically ranks active applications by CPU and private memory use.
- Shows CPU percentage, RAM usage, and each application's icon.
- Uses animated circular gauges to show each app's share of current resource use.
- Refreshes automatically and displays empty slots cleanly when fewer than four apps are active.
- Includes 16 variables for use in Macro Deck profiles and layouts.

## Widget layouts

Choose the layout that fits your profile:

- **Compact 1×1:** a responsive square tile with four small app gauges arranged in a 2×2 grid.
- **Standard 2×1:** a wider tile with the same 2×2 arrangement and more room for icons and CPU and RAM readings.

Both layouts use the same live monitor and the same four app slots. Gauge colors run cyan `#38bdf8`, green `#4ade80`, amber `#f59e0b`, and violet `#a78bfa`.

## Install from the Macro Deck Store

1. Select **Open in the Macro Deck Store** above to open Quadra's Store listing.
2. Choose **Open in Macro Deck** on the listing. Macro Deck opens the plugin page in the desktop app.
3. Select **Install**.
4. Add **Quadra — System Resource Monitor** from your profile's **Add Widget** picker and choose the 1×1 or 2×1 layout.

You can also open **Store** inside Macro Deck, search for Quadra, and select **Install** from its listing.

## Readings and variables

Quadra samples Windows applications about once per second. CPU is shown as a percentage of total system capacity, and RAM is each application group's private working-set memory. A gauge shows that application's relative share of the monitored resource score; it is not a CPU meter. Empty slots show a zero gauge, placeholder readings, and a transparent icon.

The four slots each expose a gauge fraction, app icon, CPU reading, and RAM reading through these stable variable names: `app1_frac`, `app1_icon`, `app1_cpu`, `app1_ram`, through `app4_frac`, `app4_icon`, `app4_cpu`, and `app4_ram`.

## Requirements

- Macro Deck 3.1.3 or newer
- Windows 10 or 11, x64
- .NET 10 runtime

Quadra is free and open source under the MIT License. See [LICENSE](LICENSE).
