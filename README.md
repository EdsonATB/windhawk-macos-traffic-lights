# MacOS Traffic Lights

A [Windhawk](https://windhawk.net) mod that replaces the minimize, maximize and close buttons of Windows with macOS-style **traffic lights** (red, yellow, green), placed on the right side of the title bar.

It works with classic Win32 apps and system apps such as File Explorer. Electron/Chromium apps are supported through an experimental cover mode (see [Known limitations](#known-limitations)).


## Features

- Red closes, yellow minimizes and green maximizes/restores, with the `×`, `−` and `+` glyphs on hover.
- Dots turn gray when the window is inactive, like on macOS.
- Windows that cannot be minimized or maximized show those dots grayed out; windows that only have a close button (many dialogs) show a single red dot.
- The title bar height is measured automatically, so the dots are vertically centered in any app.
- Respects DPI scaling and the system light/dark mode.
- Size, spacing and position of the dots are configurable.

## Installation

1. Install [Windhawk](https://windhawk.net) (a recent version is required).
2. Open Windhawk and click **Create a new mod**.
3. Replace the template with the contents of [`macos-traffic-lights.wh.cpp`](macos-traffic-lights.wh.cpp).
4. Click **Compile Mod**, then enable it.

Apps that were already open are picked up automatically within a moment. Programs running as administrator are only affected if Windhawk itself runs as administrator.

## How it works

**Regular windows** (Win32 apps, File Explorer, ...)

The mod removes the `WS_SYSMENU` style, so DWM stops drawing the native caption buttons, and draws the dots in a small transparent window on top of the title bar. Because only the dots are drawn, it works over Mica, tabs and any other background. A window subclass keeps the style removed and keeps `Alt+F4` working.

**Electron/Chromium apps** (experimental)

These apps draw their own caption buttons, so removing a window style does not hide them. In *cover mode* the mod leaves the window alone and places an opaque patch over the buttons, in the color of the title bar (sampled from the screen), and draws the dots on top. Windows of class `Chrome_WidgetWin_*` are detected automatically. If another app draws its own buttons, the mod also checks after a moment whether the native buttons are still visible and switches to cover mode by itself.

When the mod is disabled, the window styles are restored.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| Dot diameter | 14 | In pixels at 100% scaling. |
| Spacing between dot centers | 24 | In pixels at 100% scaling. |
| Distance from window top to dot centers | 22 | Fallback when the title bar height cannot be measured (apps that extend their content into the title bar). |
| Dot center for windows with a standard title bar | 16 | Same fallback, for apps that keep the system title bar. |
| Distance from the right edge | 18 | In pixels at 100% scaling. |
| Cover width | 140 | Width of the patch that hides the app's own buttons (Windows 11 buttons are 3 x 46 px). |
| Cover height | 32 | Fallback height of that patch. |
| Always use cover mode for these programs | `Discord.exe;claude.exe=44` | Semicolon-separated executable names, each optionally followed by `=height` (title bar height in pixels). |

## Exclusions

The mod targets all processes (`@include *`) except a list of excluded ones:

- **System processes** (`dwm.exe`, `csrss.exe`, `svchost.exe`, ...).
- **Browsers, Teams and Office**, which draw themed title bars that cannot be covered cleanly.
- **UWP apps** hosted by `ApplicationFrameHost.exe` (such as Settings), which draw their own buttons.
- **Games and anti-cheat software**, excluded by common install folders (Steam, Epic, Xbox, Riot, ...) and process names, to avoid any risk of bans.

You can change the list from the mod's **Advanced** tab in Windhawk. If you play games that use anti-cheat from other folders, add them to the exclusion list.

## Known limitations

- Cover mode works best with a solid-color title bar. With gradients or transparency the patch may be visible.
- Cover mode is experimental. It works in the Claude desktop app, but in some Electron apps (Discord, in my tests) the native buttons still show through the dots. Reports are welcome.
- Snap Layouts (hovering the maximize button) is not available.
- Apps that draw their own title bar in an unusual way may need to be excluded, or listed in *Always use cover mode*.
- Dragging windows around may lag the control behind a bit.

## Troubleshooting

- **Native buttons show through the dots:** add the program to *Always use cover mode for these programs*. If the buttons are taller than the patch, add its title bar height, for example `myapp.exe=44`.
- **Dots are too high or too low:** adjust the two *dot center* settings, or the height in the list above.
- **The mod does nothing in an app:** open the mod in the Windhawk editor and check the **Log output** tab for lines starting with `Attach`; they show the window class and the mode chosen.

## Contributing

Issues and pull requests are welcome. When reporting a problem with a specific app, please include the executable name, a screenshot of the title bar and your display scaling.

## License

See the [LICENSE](LICENSE) file.
