# Troubleshooting & FAQ

## Connection problems

### "Problem connecting to Simulator"

- Make sure MSFS is running and you're in a session with an aircraft loaded (not just at the main menu).
- Confirm SimConnect is installed and matches your simulator version. It's normally installed automatically with MSFS; if you built or repaired the sim, ensure the SimConnect SDK component is present.
- If **Auto Connect** is enabled, the app retries automatically every 5 seconds — you don't need to click Connect again.

### The app won't let me click Connect / shows a warning about my callsign or name

The app blocks connecting until you replace the placeholder **Callsign** and **Pilot Name** values with your own, and fill in a **Group Name**. See [Configuration](Configuration) for field details.

### "Transmitter is still connected to the simulator" prompt on close

This is expected — the app asks for confirmation before disconnecting so you don't lose your session by accident. Choose **Yes** to disconnect and close, or **Cancel** to keep the app open.

## Transmission problems

### The status bar shows an error instead of a round-trip time

- Verify `serverURL` in [Configuration](Configuration) is correct and reachable from your machine.
- Check your internet connection — transmissions use a 5 second HTTP timeout, after which they're reported as failed.
- If your server requires a PIN, confirm it's set correctly in the profile.

### Transmissions seem to skip occasionally

This is expected behaviour: if the server is slow to respond, the app skips a tick rather than sending overlapping requests. Occasional skips under a slow connection are normal; if it happens constantly, check your network and server response times.

## General

### Where are my settings stored?

In your Windows user profile under `%LOCALAPPDATA%` — see [Configuration](Configuration) for the exact path and how to reset to defaults.

### How do I reset everything back to defaults?

Use **File → Reset Settings to Defaults** in the app. See [Configuration](Configuration).

### Can I use this with a server other than VirtualFlight.Online?

Yes — the app sends a plain HTTP GET with query-string parameters to whatever `serverURL` you configure. Any endpoint that accepts the same parameter set (see [Configuration](Configuration) and [Architecture](Architecture)) will work.

### Still stuck?

Ask in the [VirtualFlight.Online Discord](https://bit.ly/virtualflightonlinediscordserver), post on the [forums](https://forums.virtualflight.online), or [open an issue](https://github.com/jonbeckett/vfo-transmitter-client-msfs/issues) on GitHub.
