# Using the Transmitter

## Main window

The main window has two main panels:

- **Server** — your Callsign, Pilot Name, Group Name, MSFS Server region, and Notes. These are editable text fields that save automatically as you type (and are trimmed of leading/trailing spaces when you leave the field).
- **Aircraft Data** — read-only fields showing the last snapshot received from the simulator: Aircraft Type, Latitude, Longitude, Altitude, Heading, Airspeed, Groundspeed, and Landing Rate.

A status bar at the bottom shows:
- Simulator connection status and a live one-line summary of position/heading/groundspeed/transponder while connected.
- The result of the most recent transmission — either a round-trip time in milliseconds (e.g. `142.37 ms`) or an error description.
- Elapsed connection time.

## Connecting

1. Fill in **Callsign**, **Pilot Name**, and **Group Name** — the app blocks connection while these are empty or still hold their placeholder text (`Callsign`, `Pilot Name`).
2. Click **Connect**.
3. The app starts a connection-check timer and calls into SimConnect using the form's window handle.
4. While connected, the Server fields (Callsign, Pilot Name, Group Name, MSFS Server) are disabled to prevent changing your identity mid-session.
5. A per-second timer requests a fresh data snapshot from the simulator; each response updates the UI and triggers an HTTP transmission to your configured server.

If MSFS isn't running, or SimConnect can't be reached, the status bar shows *"Problem connecting to Simulator"*. If **Auto Connect** is enabled, the app keeps retrying automatically every 5 seconds.

## Disconnecting

Click **Disconnect**, or close the window. If you're still connected when you close the app, you'll be asked to confirm — choosing **Yes** cleanly stops the timers and disconnects from SimConnect before closing.

## Menus

### File

| Item | Description |
|---|---|
| Auto Connect | Toggle automatic connection to the simulator on startup. |
| Reset Settings to Defaults | Discards saved server profiles and restores the built-in default (see [Configuration](Configuration)). |
| Exit | Closes the application. |

### View

| Item | Description |
|---|---|
| Aircraft Data | Show/hide the Aircraft Data panel. |
| Who's Online? | Opens the VirtualFlight.Online status page in your browser. |
| Radar | Opens the VirtualFlight.Online radar map in your browser. |

### Links

Quick access to the VirtualFlight.Online community, opened in your default browser:

- Website, Newsletter, Airline, Discord, Facebook, Patreon

### Help

- **About** — shows the current application version and author information.

## Transmission behaviour

- Transmissions are sent as non-blocking HTTP GET requests once per second, in step with the simulator data request.
- If a transmission is still in flight when the next data snapshot arrives, that tick is skipped rather than queuing a second overlapping request.
- All values are URL-encoded and numeric fields are always formatted with a decimal point (`.`) regardless of your Windows regional settings.

See [Architecture](Architecture) for the technical details of how data flows from SimConnect to the server.
