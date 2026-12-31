Português: [README.pt.md](README.pt.md)

<p align="center"><img src="assets/logo.svg" width="96" alt="Almighty Password Show logo"></p>

# Almighty Password Show: reveal the passwords of a page with one click

An Opera and Chrome extension switches password fields to visible text and back, entirely inside the browser.

Opera and Chrome · No account, no cloud · Free for personal use

## Screenshots

![The eye button in the password fields of a demo form](docs/screenshots/en/eye.png)

![The Status tab](docs/screenshots/en/status.png)

![The Settings tab](docs/screenshots/en/settings.png)

![The About tab](docs/screenshots/en/about.png)

## What it solves

A password typed as dots is easy to get wrong, and a long one is hard to check. One click or a shortcut reveals every password field on the page, to be checked before sending.

## How it works

1. A click on the toolbar icon, or **Alt+Shift+Y**, runs the extension on the active tab.
2. Each password field becomes a text field, including fields added later.
3. A second click restores only the fields that were changed.

## Features

- **One click.** Icon or shortcut, to show and hide.
- **Late fields.** Fields added later are covered too.
- **Safe restore.** Other text fields are never changed.
- **Eye button.** Optional, inside each password field, reachable with Tab.
- **Limits.** Cross-origin iframes and closed shadow DOM are not covered.

## Privacy and data

- Passwords and page content are never read, copied, logged or stored.
- With the eye button off, the extension acts only on the active tab, after a click or the shortcut. The eye button needs access to web pages, requested when turned on.
- Settings, languages, counts and logs stay in the browser.
- The only network request is the update check, which sends no token or cookies. It runs on opening About or with **Check now**. It only checks: nothing is downloaded or installed. Off switch: About > **Automatic check**. No analytics.

## Languages

The interface lives in plain language files. Anyone can add a missing language without changing the application. See [Add a language](docs/manual.md#add-a-language).

## Get it

Download the Opera or Chrome zip from the [latest release](https://github.com/pmsnascimento/almighty-password-show/releases/latest). Quick start: unzip, then **Load unpacked** in Developer mode.

Manual: [English](docs/manual.md) · [Português](docs/manual.pt.md)

## Licence

Free for personal use. Commercial use, copying and reverse engineering are not allowed. See [LICENSE](LICENSE).

## Technical details

Manifest V3 · JavaScript · activeTab · scripting · IndexedDB
