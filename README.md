# hidpi-mirror-displaylink

A macOS utility that mirrors a virtual HiDPI display onto a DisplayLink-connected monitor. It recreates the mirror after reconnecting, while keeping the existing primary display and the position of the other displays.

Based on [pasky/hidpi-mirror](https://github.com/pasky/hidpi-mirror) at `13acfaa0ec4b13bfce84554beebc8a09813cc2ae`. See [LICENSE](LICENSE) for the original MIT license.

## Build and try

Use a macOS toolchain with `clang` and a running DisplayLink Manager. Disable any other virtual mirroring for the target monitor before testing.

```sh
clang -fobjc-arc -framework Foundation -framework CoreGraphics \
  -framework IOKit -o hidpi-mirror hidpi-mirror.m
./hidpi-mirror 1920 1200 3502 5632
```

The arguments are logical width, logical height, CoreGraphics display vendor ID, and model ID. The example produces a 1920×1200 desktop rendered at 3840×2400. The tool owns the virtual display for as long as it runs. Press Ctrl-C to stop mirroring.

The DisplayLink detection in this version is specific to CoreGraphics vendor `3502` and USB adapter `0x17e9:0x6000`. The verified monitor reports model `5632`. Check your hardware IDs before reuse on another setup. The utility uses the private `CGVirtualDisplay` API, so macOS updates can affect compatibility.

## Start at login

1. Install the binary and copy the example plist:

   ```sh
   install -d "$HOME/Library/Application Support/hidpi-mirror" "$HOME/Library/LaunchAgents"
   install -m 755 hidpi-mirror "$HOME/Library/Application Support/hidpi-mirror/hidpi-mirror"
   cp -n local.hidpi-mirror.plist.example "$HOME/Library/LaunchAgents/local.hidpi-mirror.plist"
   ```

2. Edit the installed plist. Replace every `/ABSOLUTE/HOME` with your absolute home directory and adjust the program arguments if needed. `launchd` does not expand `~` or `$HOME` in plist values. Check the file with `plutil -lint`.
3. Load the agent from your logged-in macOS session:

   ```sh
   launchctl enable "gui/$(id -u)/local.hidpi-mirror"
   launchctl bootstrap "gui/$(id -u)" "$HOME/Library/LaunchAgents/local.hidpi-mirror.plist"
   ```

To stop the service and prevent it from starting at the next login:

```sh
launchctl disable "gui/$(id -u)/local.hidpi-mirror"
launchctl bootout "gui/$(id -u)/local.hidpi-mirror"
```

The agent restarts the utility if it exits while enabled. USB events trigger reconnect handling, with a ten-second periodic check as a fallback. The example appends output to `hidpi-mirror.log` without rotation. Repeated mode-negotiation messages can grow this file over time.

## Verification

On an Apple M5 Mac with macOS 27.0.1 and the listed adapter, USB disconnect and reconnect restored 1920×1200 HiDPI at 60 Hz automatically. The primary display and the other displays' positions and resolutions were preserved. Automatic recovery after the agent process exited was also verified. A full macOS restart and other adapter models were not tested.
