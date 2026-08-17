# Configuration

The Transmitter stores its settings using standard .NET `Properties.Settings` (user-scoped application settings). On Windows these are persisted per-user under:

```
%LOCALAPPDATA%\VirtualFlightOnlineTransmitter.exe_Url_<hash>\<version>\user.config
```

You normally never need to edit this file directly — all settings can be changed from the main window or reset from the **File → Reset Settings to Defaults** menu item.

## Server profiles

The app supports multiple **server profiles**, stored as a JSON array under the `servers` setting. Each profile describes one destination server plus the pilot details to transmit to it. The currently active profile is selected by the `selectedServer` index.

Example:

```json
[
  {
    "serverName": "VirtualFlight.Online",
    "callsign": "G-ABCD",
    "pilotName": "Jane Pilot",
    "groupName": "VirtualFlight.Online",
    "notes": "",
    "msfsServer": "WEST EUROPE",
    "autoConnect": "true",
    "serverURL": "https://transmitter.virtualflight.online/transmit",
    "pin": "1234"
  }
]
```

### Profile fields

| JSON key | Meaning |
|---|---|
| `serverName` | Human-readable name for the profile. |
| `callsign` | Pilot's callsign (e.g. `G-ABCD`). Trimmed of surrounding spaces automatically. |
| `pilotName` | Display name shown to other pilots on the network. |
| `groupName` | Group or airline the pilot belongs to. |
| `notes` | Free-text notes transmitted alongside each position update. |
| `msfsServer` | MSFS multiplayer server region the pilot is connected to (e.g. `WEST EUROPE`). |
| `autoConnect` | `"true"` / `"false"` — whether to connect automatically on startup. |
| `serverURL` | Full transmit endpoint URL, e.g. `https://transmitter.virtualflight.online/transmit`. |
| `pin` | Optional PIN used to authenticate with the server. |

When you edit a field in the UI (Callsign, Pilot Name, Group Name, Notes, MSFS Server), the app immediately updates both the JSON entry for the selected profile **and** a flat, top-level setting of the same name (e.g. `callsign`, `pilotName`). The flat keys exist so other components (like the HTTP transmitter) can read the active values without re-parsing the JSON array.

## Flat settings reference

These mirror the currently selected profile and are read directly when building each transmission:

| Setting | Purpose |
|---|---|
| `servers` | JSON array of all saved server profiles. |
| `selectedServer` | Index into `servers` for the active profile. |
| `serverURL` | Transmit endpoint used for the next HTTP GET. |
| `pin` | PIN sent with each transmission, if required by the server. |
| `callsign`, `pilotName`, `groupName`, `msfsServer`, `notes` | Values displayed in the UI and sent with each transmission. |
| `AutoConnect` | Controls whether the app connects automatically when it starts. |

## Resetting to defaults

Use **File → Reset Settings to Defaults** to discard all saved profiles and restore the built-in default server profile (pointing at the official VirtualFlight.Online endpoint). This is useful if your settings file becomes corrupted or you want to start over.

> Resetting settings does not require reinstalling the application — it simply rewrites the saved `servers` JSON and flat settings back to their shipped defaults.

## Required fields

The app will refuse to connect until **Callsign**, **Pilot Name**, and **Group Name** are all filled in with non-default values. See [Using the Transmitter](Using-the-Transmitter) for the full connection workflow.
