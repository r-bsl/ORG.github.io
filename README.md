# BSL Field Apps

The company's field apps, published as one website:

| Address | What it is |
|---|---|
| `https://ORG.github.io/` | Homepage: a button for each app |
| `https://ORG.github.io/gas/` | **Gas Monitoring**: gas rounds, CMR 21 Excel export |
| `https://ORG.github.io/gw/` | **GW Monitoring**: groundwater dips rounds, monitoring-sheet CSV |

(Replace `ORG` with the organisation's name once it exists.)

## For staff: putting an app on your phone

| Device | Steps |
|---|---|
| Android (Chrome) | Open the homepage, tap **Open** on the app, then the ⋮ menu → **Add to home screen** → **Install**. |
| PC (Chrome or Edge) | Open the app, then click the install icon at the right of the address bar. |
| iPhone | Not supported yet. |

Each app installs on its own, with its own icon: orange **GAS** and blue **GW**.
After installing, the apps work with no signal. When there's a new version, a green
"New version ready – tap to update" button appears. Your saved rounds are kept.

Rounds are saved on the device only. Export a backup at the end of each day.
**Never put backups or exported results in this repository.** It is public.

## How it fits together

```
source/field-monitoring.html   the ONE shared source for both monitoring apps
icons/                         app icons (gas.svg, gw.svg and the PNG sizes)
homepage/index.html            the homepage
build.py                       makes the website in site/ (standard Python only)
.github/workflows/pages.yml    GitHub runs build.py and publishes site/ on every change
CHANGELOG.md                   what changed in each version
```

Both apps come from one source file, so a fix is made once and both apps get it.
`build.py` makes the Gas version and the GW version from it, and adds the
install/offline/update pieces. The GW app leaves out the Excel code it doesn't need.

## Releasing a new version

1. Change `source/field-monitoring.html` and raise `APP_VERSION` (for example `1.4` → `1.5`).
2. Add a line to `CHANGELOG.md`.
3. Upload / commit the changes to the `main` branch.

GitHub rebuilds the site in about a minute. Phones pick the update up the next time
the app is opened with signal. Each version is also kept as a plain offline file
under `gas/releases/` and `gw/releases/`.

## One-time set-up

1. In the organisation, create a repository named exactly `ORG.github.io`, set to **Public**.
2. Upload everything in this folder (including the hidden `.github` folder).
3. Repository **Settings → Pages → Source: GitHub Actions**.
4. Wait for the green tick under **Actions**, then open `https://ORG.github.io/`.

To try the build on a PC: `python3 build.py`, then open `site/index.html`.
(Install and offline only work once it's on the real website.)
