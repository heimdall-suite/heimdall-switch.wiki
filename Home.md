**heimdall-switch** is a wireless power switch for RC vehicles, part of
the [Heimdall Suite](https://github.com/heimdall-suite). It switches a
load, such as the power to a boat's electronics, on command from the transmitter,
over its own Bluetooth LE link rather than the vehicle's RC link, so it
keeps working whatever state that link is in. It began as a replacement
for a Jeti SPS-20 magnetic switch, but is built to serve any boat,
plane or car.

The transmitter sends the command through
[heimdall-module](https://github.com/heimdall-suite/heimdall-module/wiki)
in its module bay; the switch acknowledges, and the radio shows the
result. A button on the switch itself toggles it, or pairs it when held
longer.

## Status

**Hardware only, not built yet.** A first schematic and PCB are drawn in
KiCad; no switch has been made or tested. There is no firmware, and the
nRF52 toolchain isn't chosen yet. Nothing here is ready to use.

## Where things are

| What | Where |
|---|---|
| Overview and how it's triggered | The repo's [README](https://github.com/heimdall-suite/heimdall-switch#readme) |
| Hardware: MCU, power, switching stage, open items | [`.docs/hardware.md`](https://github.com/heimdall-suite/heimdall-switch/blob/main/.docs/hardware.md) |
| Radio protocol, pairing, the transmitter's Lua widget | [`.docs/protocol.md`](https://github.com/heimdall-suite/heimdall-switch/blob/main/.docs/protocol.md) |
| What's kept across power loss | [`.docs/persistence.md`](https://github.com/heimdall-suite/heimdall-switch/blob/main/.docs/persistence.md) |
| Schematic and PCB (KiCad) | [`hardware/kicad/`](https://github.com/heimdall-suite/heimdall-switch/tree/main/hardware/kicad) |
| Work in progress | [Issues](https://github.com/heimdall-suite/heimdall-switch/issues) |

This wiki gets user pages once there is a switch to use.
