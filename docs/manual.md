# Password Show user manual

The summary and install steps are in the [README](../README.md). A Portuguese version is in [manual.pt.md](manual.pt.md).

## What it does and how it works
With one click, the password fields on the page become visible text, and another click restores them as they were. The extension only changes how the field is displayed: it never reads, copies or sends the content.

**Privacy.** It only acts on the active page (the `activeTab` permission). Passwords and page content are never read, copied, logged or stored (covered by a test). The only network request is the update check, which sends no token or cookies. No analytics.

## Install

1. Download `almighty-password-show-opera.zip` (Opera) or `almighty-password-show-chrome.zip` (Chrome) from the [latest release](https://github.com/pmsnascimento/almighty-password-show/releases/latest) and unzip it to a permanent folder.
2. Open `opera://extensions` or `chrome://extensions` and turn on **Developer mode**.
3. Press **Load unpacked** and select that folder.

## How to use

1. Open the page with the password field.
2. Click the Password Show icon or press the shortcut. Every password field on the page shows its text.
3. Click again to hide them. Only the fields it showed are hidden again; other text fields are never changed.
4. Optional: in **Options** turn on the eye button. It adds an eye inside each password field, reachable with Tab, and hides the password before a form is sent.

![The eye button in the password fields of a demo form](screenshots/en/eye.png)

![The Status tab](screenshots/en/status.png)

The suggested shortcut is **Alt+Shift+Y**. If the browser does not set it, or another key is preferred, a shortcut can be chosen at `chrome://extensions/shortcuts` (Opera: `opera://extensions/shortcuts`).

## Settings

Right-clicking the toolbar icon and choosing **Options** opens the settings page. Tabs: Status, Settings, Monitoring, About.
**Settings** has the theme, the monitoring switch, the eye icon (off by default) and shows the shortcut.
**Export settings** and **Import settings** use one JSON file; the eye icon is not part of it, since the browser has to ask for that access.
**Reset** restores the defaults.

![The Settings tab](screenshots/en/settings.png)

## Monitoring

The **Monitoring** tab has the log (level, file size, files to keep, retention, **Copy info**) and one chart of
resources with live, 1 h, 24 h and 7 d ranges. Its code is loaded only when the tab is opened.
The **Monitoring** switch (also on Settings) stops sampling and history writes; the history and the log are kept.

- Memory is the JavaScript memory of the open window only, not of the background worker.
- Disk used is the browser estimate of the stored data. Browsers give extensions no CPU or disk I/O figures.
- History is recorded after the tab is opened, while the window stays open.
- There is no log folder or config folder.

![The Monitoring tab](screenshots/en/monitoring.png)

## Add a language

English and European Portuguese are included. The language is chosen on the **About** tab. Anyone can add a translation. No rebuild is needed.

1. Open the **About** tab and press **Export English**.
2. Fill in `_code` (short and unique, such as `fr` or `x-mine`) and `_name` (the name shown in the list), then translate the texts. The keys stay unchanged.
3. Press **Import language** and choose the file (up to 1 MB). The extension checks it and the language appears in the list.

A file with missing keys, unknown keys or empty texts is refused. The imported language is kept in the storage of the extension. Translations can be sent through Issues.

## Updates

![The About tab](screenshots/en/about.png)

The extension only checks for updates: nothing is downloaded or installed by itself, and no notification is shown.

- **When:** on first opening the **About** tab, with **Automatic check** on (the default), and with **Check now**. There is no background check.
- **What is sent:** one request to the public GitHub releases API (`api.github.com`), without token or cookies. As with any web request, GitHub sees the IP address.
- **Result:** a newer version is named in the tab, and **Get update** opens the releases page on GitHub. With no newer version, the button reads **Up to date**.
- **Switch off:** **About** > **Updates** > **Automatic check**. **Check now** keeps working.
- **To update:** download the new zip, replace the files in the same folder and reload the extension on the extensions page. Keeping the same folder keeps settings and data.

## Report a problem

**About** has **Report a problem**. The preview is exactly what leaves: addresses, paths, e-mail addresses, keys and similar
data are removed. **Save as zip** downloads it, **Copy** copies it, and **Open issue** opens a new
GitHub issue with type and description filled in; the zip has to be attached there by hand. After an unexpected error, the next start shows the form once.

No data is collected or sent without an explicit click: no telemetry, no background or automatic upload. The only network request
made by the extension is the update check, which can be switched off.

**Logs** takes the last session (since the browser started), the last 24 hours (default) or the last 7 days, up to 2 MB of log text. **Add file...**
attaches screenshots or other files chosen by hand (at most 5 files and 10 MB in total; unsafe names are refused). Their names are cleaned, but
their content is **not redacted**; they go only into the zip.

![The Report a problem form](screenshots/en/report.png)

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](../LICENSE).
