# btop Monitor Plasma Widget

A transparent KDE Plasma 6 widget that continuously displays a btop-style dashboard with live CPU, memory, network, disk, battery, and process information.

## Install

Requirements: KDE Plasma 6, CMake, Extra CMake Modules, and the Plasma development package.

```sh
./install.sh
```

Add **btop Monitor** from the Plasma widget chooser. Right-click the widget and open **Configure btop Monitor** to choose which panels are shown, select the panel layout, set the update interval, and switch the graph style between lines, bars, and blocks/steps.

The widget is a passive dashboard rather than a launcher or button. It reads local `/proc` data and uses standard system commands for the process list. No background service is required.

## License

The project is licensed under the Apache License 2.0. See [LICENSE](LICENSE).

## Configuration

The configuration dialog controls panel visibility, UI version (current or Widget 1/classic), panel layout/order, update interval, graph style and history length, network interface/details, process count/sorting, panel opacity, font scale, spacing, profiles, privacy mode, temperature warning level, and color schemes. Hardware sensors, GPU/VRAM, temperatures, fans, connection status, multiple interfaces, IP addresses, wireless signal, and mounted filesystems are detected when available.

The optional in-widget fan slider can be enabled on the Data settings page and
exposes a 0–100% target. Its separately gated Advanced Cooling mode maps the
slider to the firmware-backed power-saver, balanced, and performance profiles
through `powerprofilesctl`, with an automatic performance fallback at the
configured temperature warning. It never writes unknown PWM or embedded-
controller files. The current platform profile and available fan RPM readings
remain visible in the hardware panel.

## Visual UI matrix

Run `./tools/visual-ui-matrix.sh` from a Plasma session to exercise the
dashboard layouts, graph styles, color schemes, profiles, panel visibility,
ordering, zoom, history, and dense settings. It restarts Plasma for each
case, stores full-screen samples in `screenshots/`, and restores the original
applet configuration when it finishes.

## KDE Store package

Version 1.11 adds CPU, GPU and NVMe temperature history lines to the hardware
panel. Version 1.12 adds validated settings export/import with an automatic
backup before importing. Version 1.13 adds temperature statistics and graph
visibility controls. Version 1.13.1 fixes the mismatch between the visible
dashboard and Plasma's desktop hitbox.

The `btop-plasma-widget-v1.13.1.plasmoid` archive is generated from the
`package/` directory and can be uploaded to the KDE Store under **Plasma 6
Monitoring**. Build it with:

```sh
cmake -B build-store -S . -DPACKAGE_PLASMOID=ON
cmake --build build-store
```
