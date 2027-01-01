# Computer Temps

<a href="https://macro-deck.app/store/dev.neonluminati.temps"><img alt="Open in the Macro Deck Store" src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png" height="56"></a>

Macro Deck 3 plugin that shows CPU, GPU, RAM, SSD, and coolant temperatures on the deck. It reads the Linux hardware sensors already exposed by the kernel. Readings stay on the computer.

The same package runs on Linux x64 and Linux arm64.

## What it shows

- A deck widget that graphs CPU, GPU, RAM, or a chosen SSD temperature the same way the built-in History Graph widgets graph load.
- A single cell shows one device. Both RAM slots can share one tile, RAM 1 on top and RAM 2 on the bottom. Stretch the widget across a row to graph CPU, GPU, RAM, and each SSD side by side, labelled with the device name.
- Stretch the widget to two columns and several rows to show a dashboard of the clock, CPU load, GPU load, RAM usage, and the temperature graphs. Widget settings choose which of those readings appear, the order they appear in, list each SSD and RAM module, and let you rename them. Names sit in the top left of each reading.
- The existing widget settings stay available: device, Celsius or Fahrenheit, title, name size and colour, number size and colour, graph colour, subtitle, wide-tile sensors, both RAM slots, each SSD, the temperature scale, accent colour, thresholds, background, and actions. The title starts as the device name and can be changed. The name sits in the top left and the number stays in the centre of the tile. A coolant temperature option is available when the cooler publishes that reading.
- Variables `temps_cpu`, `temps_gpu`, `temps_coolant`, `temps_ram`, and `temps_ssd` if you want the numbers on other buttons. `temps_ram` and `temps_ssd` are the hottest module and drive.

Supported sensors include AMD and Intel CPU chips, the graphics drivers listed below, coolant as described below, RAM modules that publish `spd5118`, `jc42`, or `ee1004`, NVMe drives, and SATA SSDs that publish `drivetemp`. A machine that does not expose one of those sensors shows a dash for that reading.

## Graphics support

GPU temperature is read from the Linux hwmon chip published by the graphics driver:

- AMD: `amdgpu`
- NVIDIA: `nvidia` from the proprietary driver, or `nouveau` from the open driver
- Intel: `i915` or `xe`, when that driver publishes a temperature sensor

GPU load is read from `gpu_busy_percent` under `/sys/class/drm/card*/device/`. The `amdgpu` driver publishes that file. The NVIDIA drivers `nvidia` and `nouveau`, and the Intel drivers `i915` and `xe`, do not publish `gpu_busy_percent`, so GPU load shows a dash on those cards.

## Coolant

Coolant temperature is optional. The plugin reads it from the first source that publishes a reading:

- Kernel hwmon cooler sensors, including chips named for Kraken, Corsair, Aqua Computer, Asetek, NZXT, or liquidctl
- [Cooler Control](https://github.com/Neonluminati/CoolerControl), the Commander control app, at `http://127.0.0.1:27111/sensors`
- `liquidctl status --json`, when liquidctl is installed
- A Corsair Commander Core (`1b1c:0c1c`), Commander Core XT (`1b1c:0c2a`), or Commander ST (`1b1c:0c32`) directly over USB/HID, when Cooler Control is not holding the device

## Set up

1. Install Computer Temps from the Macro Deck Store, or install a local `.macroDeckPlugin` package from Integrations.
2. Add the Computer Temps widget to a deck page.
3. Drag it wider so it sits as a bar.

## License

MIT. See [LICENSE](LICENSE).
