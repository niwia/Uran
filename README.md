<img width="3397" height="1298" alt="uran" src="https://github.com/user-attachments/assets/b664f362-4412-4bb6-9924-6121a6eecb10" />

A [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader) companion plugin for [ASSella](https://github.com/niwia/ASSella).

Registers Steam games into SLSsteam using **AT0-M** (Steam native download) mode, manages your AT0-M library, and shares one Hubcap API key and config with ASSella.

> **Note:** Uran cannot install or manage SLSsteam Lua plugins or automatically enable `Plugins: yes` yet. Set those up in [ASSella](https://github.com/niwia/ASSella) first, and Uran will handle everything else.

---

## Companions: Epsilon & Photar

Don't need Game Mode? You can use Uran's backend on desktop Linux or Steam Deck Desktop Mode without Decky:

- **Epsilon**: A lightweight `systemd --user` bridge on `127.0.0.1:1952` (starts on demand, exits after 120s idle) that powers the [AT0-M web console](https://assella.pages.dev/at0m) and browser integration.
- **Photar**: A Tampermonkey userscript that adds an **Add to at0-m** button directly onto Steam Store and SteamDB pages.

Install Epsilon with one command:

```bash
curl -fsSL https://raw.githubusercontent.com/niwia/Uran/main/install_epsilon.sh | bash
```

See [Epsilon installtion](https://assella.pages.dev/epsilon) for setup details, Photar installation, and check this repo for API docs.
If you already have ASSella installed you can see them at settings - Companions tab

---

## Installation

### Option 1: DeckyHub (Recommended)
1. Install [DeckyHub](https://github.com/mazillka/deckyhub-plugin) in Decky Loader.
2. Search for **Uran** and install it directly. Updates will also show up in DeckyHub.

### Option 2: Manual ZIP
1. Download `Uran.zip` from the [latest release](https://github.com/niwia/Uran/releases/latest).
2. Open the Quick Access Menu (`...`) → **[Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader)** → **Settings** (gear icon).
3. Enable **Developer Mode**.
4. Go to **Developer** → **Install Plugin from ZIP** and select `Uran.zip`.

---

## Requirements

- [Decky Loader](https://github.com/SteamDeckHomebrew/decky-loader)
- [SLSsteam](https://github.com/AceSLS/SLSsteam) with `Plugins: yes` and required Lua plugins installed via [ASSella](https://github.com/niwia/ASSella)
- A [Hubcap API](https://hubcapmanifest.com) key

---

## Features

- **Search & Inject**: Search Steam games by name or AppID and register their depots, DLCs, and decryption keys into SLSsteam in one atomic pass.
- **Steam Store Button**: Adds an **Add to at0-m** button directly in the Game Mode Store (requires Steam's CEF debugging port).
- **AT0-M Library Manager**: Toggle individual DLCs, refresh keys/depots, apply per-game integrations (**SLSonline**, **NetSock**, **EOS Proxy**), or cleanly uninstall games.
- **Shared Hubcap Key & QR Entry**: Shares your Hubcap key with ASSella and lets you paste a new key from your phone via QR code—no on-screen keyboard needed.
- **Direct + Proxy Fallback**: Connects directly to Hubcap and automatically falls back to the edge proxy only on network-level blocks.
- **Steam Context Menu Hooks**: Quick actions inside Steam's **Manage** menu (FakeAppId 480, Fetch DLCs, Refetch Manifests, Why not downloading?).

---

## Building from Source

```bash
git clone https://github.com/niwia/Uran
cd Uran
npm ci
npm run build
./devinstall.sh
```

Run `npm run package` to build `Uran.zip`, and `npm test` to run the backend test suite.

---

## License

MIT License.
