# fsAPI — Internet Radio Remote Control

A single-file browser-based remote control for internet radios powered by **Frontier Silicon** (now Silicon Labs) chipsets. No server, no install — just open the HTML file.

---

## Setup

### 1. Find your radio's IP address

- Check your router's DHCP client list, or
- On the radio itself: **Menu → Settings → Network → View Settings → IP Address**

### 2. Open the remote control

Open `radio-control.html` directly in any browser (Chrome, Firefox, Edge):

```
file:///path/to/radio-control.html
```

Or serve it locally if needed:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/radio-control.html
```

### 3. Configure the device

On first launch a **Device Setup** modal opens automatically. Enter:

| Field | Description | Default |
|-------|-------------|---------|
| **Radio IP address** | Local IP of the radio (e.g. `192.168.1.50`) | `192.168.1.1` |
| **PIN** | Access PIN set on the radio | `1234` |

Click **Save & connect** — the page reloads and connects immediately.

To change these later, click **configure** in the top bar at any time.

> **Where to find the PIN:** Most radios use `1234` by default. If yours was changed: Menu → Settings → Internet Radio → Frontier Silicon Portal.

---

## Features

### Now Playing
- Station name and current track/artist, refreshed every 5 seconds
- Animated signal bars while streaming
- Status indicator: *now playing* / *buffering* / *standby*

### Controls
- **Power** — toggle on/standby
- **Volume** — slider (0–32), updates in real time
- **Mute** toggle
- **Prev / Next preset** navigation buttons

### Search Stations
Search the radio's built-in station database (Frontier Silicon's online catalogue):

1. Type a station name in the search bar
2. Results appear after ~2 seconds (the radio fetches them from the internet)
3. Click a result to start playing immediately

> Search works only when the radio is in **Internet Radio** mode and has an active internet connection.

### Recently Listened
Every station you play — from search or presets — is saved automatically in the browser's `localStorage`:

- Shows up to 8 recent stations with relative timestamps (*2m ago*, *1h ago*, etc.)
- Click any entry to replay it (re-searches and selects automatically)
- Click **×** on an entry to remove it
- Timestamps update every minute

### Mode Selector
Switch the radio's input source: Internet Radio, Spotify, Music Player, DAB, FM, AUX in.

### Presets
Quick access to the radio's saved preset stations (slots 1–10). Presets are defined in the `PRESETS` array in the HTML file — edit them to match what's saved on your radio.

---

## Compatibility

Works with any radio that exposes the **Frontier Silicon FSAPI** over HTTP. This includes devices from:

- Hama
- Roberts
- Pure
- Majority
- Medion
- Various OEM devices using the Frontier Smart / wifiradio-frontier.com platform

The radio must be on the **same local network** as the computer running the browser. The API uses `Access-Control-Allow-Origin: *` so no proxy is needed.

---

## Customising Presets

The preset list in the UI reflects slot names at positions 1–10. To update them, edit the `PRESETS` array near the top of the `<script>` section in `radio-control.html`:

```js
const PRESETS = [
  'Station Name 1',
  'Station Name 2',
  // ...up to 10 entries
];
```

These are display labels only — the actual preset slot is determined by position index, matching what is stored on the radio device itself.

---

## How It Works

The remote uses the **FSAPI** (Frontier Silicon API), an HTTP-based protocol exposed on port 80 of the radio. All requests are plain `GET` calls — no libraries or build tools required.

Key endpoints used:

| Action | Endpoint |
|--------|----------|
| Create session | `GET /fsapi/CREATE_SESSION?pin=PIN` |
| Get power state | `GET /fsapi/GET/netRemote.sys.power` |
| Set volume | `GET /fsapi/SET/netRemote.sys.audio.volume?value=N` |
| Get now playing | `GET /fsapi/GET/netRemote.play.info.name` |
| Enter nav mode | `GET /fsapi/SET/netRemote.nav.state?value=1` |
| Set search term | `GET /fsapi/SET/netRemote.nav.searchTerm?value=query` |
| Navigate to item | `GET /fsapi/SET/netRemote.nav.action.navigate?value=N` |
| List nav items | `GET /fsapi/LIST_GET_NEXT/netRemote.nav.list/-1?maxItems=20` |
| Play nav item | `GET /fsapi/SET/netRemote.nav.action.selectItem?value=N` |
| Select preset | `GET /fsapi/SET/netRemote.nav.action.selectPreset?value=N` |

### Search flow

The station search navigates the radio's internal menu tree:

```
nav.state = 1          (enter browse mode, reset to root)
navigate(2)            (enter "Stations" folder)
LIST (confirm position)
searchTerm = "query"
navigate(2)            (enter "Search stations" — triggers async fetch)
LIST_GET_NEXT          (poll until not FS_NODE_BLOCKED, ~1–2s)
selectItem(key)        (play chosen station)
```

---

## License

See [LICENSE](LICENSE).
