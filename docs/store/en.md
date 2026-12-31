# Almighty Password Show: store listing

## Summary

Show and hide the passwords of a page with one click, to check the text before the form is sent.

## Description

A password typed as dots is easy to get wrong, and a long one is hard to check. Password Show reveals the password fields of the page with one click, and hides them again.

Features

- Click the toolbar icon to show every password field, and click again to hide them.
- Keyboard shortcut: Alt+Shift+Y is suggested. If the browser does not set it, one can be chosen on its extension shortcuts page.
- Covers frames from the same site and fields added while the passwords are visible.
- Only the fields it showed are hidden again. Other text fields are never changed.
- Optional eye button inside every password field, reachable with the Tab key. A password shown with it is hidden again before the form is sent.
- English and European Portuguese. Other languages can be imported from a file.

Good to know

- Frames from another site and closed shadow DOM are not covered. The eye button also does not reach open shadow DOM.

Privacy

- Passwords and page content are never read, logged or stored.
- With the eye button off, nothing runs on a page before a click on the icon or the use of the shortcut.
- No analytics and no account.
- Settings, use counts and a log of fixed messages stay in the browser. Page addresses are never kept.
- The only network request is the check for a new version. It asks the public GitHub releases API when the About tab is opened (it can be switched off) or with Check now, and sends no token or cookies. It only checks: nothing is downloaded or installed by itself. The switch is About > Updates > Automatic check.
- A problem report leaves only when it is sent by the user. Addresses, paths, e-mail addresses and keys are removed from its text, and a preview is shown first. Attached files are not changed.

## Permissions justification

### activeTab

Gives access to the current tab only after a click on the icon or the use of the shortcut.

### scripting

Switches the password fields of that tab between hidden and visible, and adds or removes the script of the eye button when that option is turned on or off.

### Optional host permissions (http://*/*, https://*/*)

Used only by the eye button, which has to appear on any page with a password field. Nothing is granted at install: the browser asks when the option is turned on, and turning it off gives the access back.

## What's new

### 0.9.3

- A frame loaded while passwords are shown is no longer revealed by the click that hides them.
- Two quick clicks on the icon are handled one after the other.
- Damaged stored data no longer stops the status counts, the log or the problem report.
- The update check gives up after 10 seconds.
- The problem report also removes values written as senha or palavra-chave.

### 0.9.2

- The suggested shortcut is now Alt+Shift+Y, because Chrome uses Alt+Shift+P itself.
- The keyboard shortcut is described as suggested: the browser may leave it unset.
- The European Portuguese texts use impersonal wording.

### 0.9.1

- New Status tab with the current state, counters and summary tiles.
- Better number fields, with their own buttons, mouse wheel and arrow keys.
- Same size buttons, switches for on/off options and updated colours and tooltips.
- The About tab has one link to the other apps.
