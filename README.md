<div align="center">

# peer

**See who's tracking you. Take control.**

A privacy-focused browser extension that reveals tracking services, blocks known tracker requests, and removes tracking parameters from links — locally, in your browser.

[![Chrome Web Store](https://img.shields.io/badge/Chrome-Install-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/hafcljpomphkcacdigmknhjhnhkfnnkl)
[![Firefox Add-ons](https://img.shields.io/badge/Firefox-Install-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white)](https://addons.mozilla.org/en-US/firefox/addon/peer-tracker-protection/)

[GitHub Releases](https://github.com/crocs/peer/releases) · [Features](#features) · [Installation](#installation) · [Privacy](#privacy) · [Build](#build-from-source)

[![peer in action on Google](assets/peer.gif)](https://github.com/crocs/peer/releases/download/v0.6.0/peer-guide.mp4)

*Click the preview to watch the full demo.*

</div>

## Features

| Feature | What it does |
| :--- | :--- |
| **See** | Identifies known tracking services contacted by the current website and groups known operators by company. Always on. |
| **Block** | Blocks network requests that match bundled tracker rules. |
| **Peer back** | Removes known tracking parameters from links you follow. |
| **Site exceptions** | Allows individual endpoints or pauses protection for an entire website when something breaks. |
| **Local history** | Optionally keeps a seven-day history of detected companies on your device. |

Block and Peer back are enabled by default and can be toggled independently. **Enable all** turns both on together. Existing settings are preserved when upgrading.

## Installation

### Browser stores (recommended)

| Browser | Install |
| :--- | :--- |
| Chrome | [Chrome Web Store](https://chromewebstore.google.com/detail/hafcljpomphkcacdigmknhjhnhkfnnkl) |
| Firefox / LibreWolf | [Mozilla Add-ons](https://addons.mozilla.org/en-US/firefox/addon/peer-tracker-protection/) |

Open the store in your browser and confirm the installation. Pin peer to the toolbar and reload any websites that were already open.

<details>
<summary><strong>Windows installer</strong></summary>

<br>

Download the [Windows installer (v0.6.0)](https://github.com/crocs/peer/releases/download/v0.6.0/peer-0.6.0-windows-setup.exe) and choose your browser. Setup extracts the extension into your user folder.

1. Copy the installation path shown on the final screen and open your browser.
2. For Chrome or Edge, open `chrome://extensions` or `edge://extensions`.
3. Enable **Developer mode**, select **Load unpacked**, and choose the installed extension folder.
4. When updating an extension installed from the same folder, click **Reload** on peer.

</details>

<details>
<summary><strong>Manual installation (ZIP)</strong></summary>

<br>

Download the archive for your browser from [GitHub Releases](https://github.com/crocs/peer/releases).

| Browser | Download | Minimum version |
| :--- | :--- | :--- |
| Chrome | [ZIP](https://github.com/crocs/peer/releases/download/v0.6.0/peer-0.6.0-chrome.zip) | 128+ |
| Edge | [ZIP](https://github.com/crocs/peer/releases/download/v0.6.0/peer-0.6.0-edge.zip) | 128+ |
| Firefox / LibreWolf | [ZIP](https://github.com/crocs/peer/releases/download/v0.6.0/peer-0.6.0-firefox.zip) | Desktop 140+ |

**Chrome and Edge**

1. Extract the ZIP archive.
2. Open `chrome://extensions` or `edge://extensions`.
3. Enable **Developer mode** and click **Load unpacked**.
4. Select the folder containing `manifest.json`.

**Firefox and LibreWolf**

1. Open `about:debugging#/runtime/this-firefox`.
2. Click **Load Temporary Add-on** and select the ZIP file directly.

Temporary installations are removed when the browser restarts. Use Mozilla Add-ons for a permanent installation.

</details>

## How to use

1. Open any ordinary website and click peer in your browser toolbar.
2. See which known tracking services the website contacted.
3. Expand a company to inspect its latest detected endpoint and the matching filter list.
4. If something breaks, select **Allow here** next to the relevant endpoint and reload the page.

For URL-based rules, peer displays the bundled filter pattern without including your browsing paths or query values in the example.

An endpoint exception covers requests from the current site and its subdomains to the selected endpoint and its subdomains. Remove exceptions from the same row or in Settings. You can also pause protection for the whole site.

Peer back skips signed links and common login and payment paths. The interface starts in English; Russian is available under **Settings → Language**. An on-page eyes indicator and seven-day local history are optional.

## Privacy

**No account. No server. No telemetry.**

Request matching, blocking, and link cleanup run locally in your browser. Optional history and the on-page indicator are disabled by default. When enabled, history stores hostnames and company counts on your device and can be cleared in Settings.

Brand artwork is bundled with the extension. Chrome and Edge use the browser's local site icons; Firefox displays a globe icon for the site.

The full privacy policy is available under **Settings → Privacy policy**.

## Tracker coverage

| Bundled filter data (v0.6.0) | Entries |
| :--- | ---: |
| Distinct domain entries (combined lists) | 72,888 |
| Known tracking aliases (included in the combined domain count) | 40,178 |
| Analytics and advertising providers covered by the alias data | 16 |
| Contextual filters | 8,458 |
| Compatibility exceptions | 854 |

peer uses domain and request-pattern rules from [EasyPrivacy](https://easylist.to/), along with selected [AdGuard](https://github.com/AdguardTeam/cname-trackers) CNAME tracking alias data.

<details>
<summary><strong>How detection and blocking work</strong></summary>

<br>

- Rules can match domains or URL patterns, including requests such as `/matomo.php` on websites outside the domain list.
- Matching can depend on the resource type, the requesting site, and whether the destination is third-party.
- General domain blocks apply to third-party resources. Compatibility exceptions take precedence.
- Known CNAME tracking aliases can match a website's own subdomain without requiring DNS lookups.
- Known operators are grouped by company. Unattributed endpoints appear under **Other trackers**, without guessing their owner.

Company descriptions explain what a service can collect. They do not reveal the contents of a particular request or a company's advertising profile.

</details>

<details>
<summary><strong>Browser support and limitations</strong></summary>

<br>

- Protection applies to ordinary HTTP and HTTPS websites where the extension has access. Browser-internal pages and extension stores are restricted.
- First-party and server-side tracking may not be covered.
- Chrome and Edge can display confirmed blocking actions after you open peer from the toolbar. Firefox displays requests peer detected on the page.
- Blocking and site exceptions use native browser network rules in all three builds.
- Cosmetic filtering, redirects, and script injection are outside the network filter set.
- Peer back does not change your IP address or browser fingerprint.

</details>

## Build from source

**Requirements:** Node.js 24 or newer.

```sh
npm ci
npm run build
```

Load `.output/chrome-mv3` as an unpacked extension.

| Command | Purpose |
| :--- | :--- |
| `npm run build` | Build Chrome |
| `npm run build:edge` | Build Edge |
| `npm run build:firefox` | Build Firefox |
| `npm run zip` | Build all three release archives in `.output/` |
| `npm run zip:source` | Package committed source from a clean release checkout |
| `npm run update:filters` | Refresh EasyPrivacy and selected AdGuard filter data |
| `npm run setup:windows` | Build the Windows installer after `npm run zip` |

<details>
<summary><strong>Reproducible Firefox build, filter updates, and Windows packaging</strong></summary>

<br>

**Firefox submission:** Extract the source archive, run `npm ci` and `npm run build:firefox`, then compare `.output/firefox-mv3` with the contents of the Firefox release ZIP.

**Filter updates:** Filter data is pinned in the repository. Run `npm run update:filters`, then `npm run build` to compile the updated data. Installed copies receive filter changes with new releases.

**Windows installer:** Run `npm run zip`, then `npm run setup:windows` on Windows with Inno Setup 7 on `PATH`, or set `ISCC` to the compiler executable.

</details>

## License

Application code is licensed under the [MIT License](LICENSE).

- EasyPrivacy data and derived rules: [CC BY-SA 3.0](data/LICENSE.txt), attributed to the EasyList authors.
- AdGuard tracking alias data: [MIT License](data/adguard-LICENSE.txt).
- Brand assets retain their respective rights and source notices.
