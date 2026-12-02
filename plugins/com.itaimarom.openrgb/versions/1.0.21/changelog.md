OpenRGB lighting on your deck: profiles, colours, hardware effects, brightness and album-art sync.

**Thirteen actions**
Load, cycle and save profiles; set a colour over every device, one device, one zone or one segment with an
optional fade; switch a hardware effect mode with brightness, speed and direction; toggle everything off
and put back exactly what was there; flash an alert colour and restore the previous look; rescan devices;
start and stop album-art sync; stop every effect page and restart them.

**Seven variables, three writable**
`openrgb_connected`, `openrgb_device_count`, `openrgb_active_profile`, `openrgb_lights_on`, plus
`openrgb_brightness` and `openrgb_speed` for the built-in Slider widget, which now follows the finger
instead of waiting for release. Writes are throttled inside the plugin.

**Brightness works on rigs whose modes have no brightness range**
OpenRGB's SDK has no brightness command, and most controllers report Direct mode without a hardware
range. The plugin scales the colours it writes, and dragging the slider repaints what is already showing.

**Running effects, handled honestly**
The Effects Plugin repaints its LEDs many times a second and its SDK can only stop the first page per
effect type. The plugin stops what it can, then switches to an effects-off profile - a copy of the profile
that is showing with every effect marked not to start, so all pages survive and Get Lights On works
afterwards.

**Buttons that tell the truth**
A colour button carries a live swatch of what the LEDs show, and every write is read back: a device that
keeps fewer LEDs than asked for is reported as `Name (kept/total)` instead of claiming success.

**Requirements**
Macro Deck 3.0 or newer and OpenRGB running with its SDK server started (port 6742), on the same machine
or on the LAN. Brightness needs SDK protocol 3 or newer. Builds for Windows x64, macOS arm64 and Linux
x64.
