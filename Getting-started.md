# Getting started

Want to look first? The [project website](https://silverwrx03.github.io/craft-conductor/) has **Try the demo** and **Download** (under **Menu** on a phone).

![Signing in the first time](images/sign-in.png)

![Choosing your own password](images/choose-password.png)

![Then, once: where to keep your servers, backups and exports](images/choose-folders.png)

#### Install it

1. Download Craft Conductor from the [releases page](https://github.com/silverWRX03/craft-conductor/releases/latest): Windows, Mac (Apple silicon) or Linux.
2. Open the file. If Windows or your Mac stops it, see **If Windows or your Mac blocks it** below.
3. Craft Conductor opens in your browser. Press **Run my own server**, and the control panel opens in a new tab.
4. Read the notice (what Craft Conductor does and doesn't do) and accept it.
5. Sign in with the password `PASSWORD` (in capitals), then choose your own (see **Your password** below).
6. Choose where your files go (see **Where your files go** below). The usual places are fine.
7. Make your first server: the **New server** page walks you through it (see **The guided setup**).

> Joining a friend's server instead? Press **Join a friend's Minecraft server** in step 3, and see **For friends: joining a server**.

#### If Windows or your Mac blocks it

Craft Conductor isn't code-signed yet, so the first start can take an extra step.

- **Windows says it "protected your PC":** choose **More info**, then **Run anyway**.
- **Windows blocks it with no Run anyway button:** that's **Smart App Control** (on some new Windows 11 PCs). Open **Windows Security → App & browser control → Smart App Control settings** and turn it **Off**. Open Craft Conductor, then turn Smart App Control back **On** the same way.
- **Older Windows 11 can't turn Smart App Control back on** without reinstalling Windows. On those, use another computer instead of turning it off.
- **Mac:** the first time, a double-click doesn't open it (macOS says Apple could not verify it), because Craft Conductor isn't notarized by Apple yet. Right-click → **Open** doesn't get past that any more. Open **Terminal** (Applications → Utilities) and run the lines below, once. After that, double-clicking it works.

```sh
cd ~/Downloads
chmod +x craft-conductor-macos-arm64
xattr -d com.apple.quarantine craft-conductor-macos-arm64
./craft-conductor-macos-arm64
```

(If `xattr` says "No such xattr", that's fine: carry on.)

#### Your password

- The first password is `PASSWORD`. Craft Conductor asks you to change it right away.
- Choose a password (4 or more characters) or a PIN (4 to 8 digits). A PIN only works in a browser on this computer.
- **Your password needs** lists the rules and ticks each one off as you type.
- To use Craft Conductor from your phone or another computer, the password must be **strong**: 12 or more characters, with an uppercase letter, a lowercase letter and a special character (like ! ? # %). With remote access on, the list asks for that.

#### Where your files go

Craft Conductor asks once: **Where should Craft Conductor keep your files?**

- **Servers:** worlds, mods and settings.
- **Backups:** saved copies of your servers.
- **Exports:** servers packed up to move to another computer.

To keep one somewhere else (another drive, say), press its **Change…**, pick a folder and press **Use this folder**. **New folder…** makes one. On the server's own computer, **Browse…** opens your usual folder picker instead.

Then press **Use these folders**. You can change them later in **Craft Conductor settings → Folders** (see **Where Craft Conductor keeps things**).

#### Closing the tab

- **Closing the browser tab doesn't stop Craft Conductor.** Your servers keep running, and anything in progress (making a server, an update) carries on.
- To come back, open Craft Conductor again from its icon.
- To stop everything, press **Quit** at the bottom of the menu. Every server saves its world and stops first, one that's still starting too: that can take a minute or two.
- If closing the tab would lose something (an upload, unsaved settings, a half-filled form, a mod test's report), your browser asks first ("Leave site?").

### The guided setup

The first time, before you have a server, the **New server** page goes one step at a time:

![The guided setup: New server one step at a time](images/guided-setup.png)

- **Quick start:** pick a ready-made setup, or press **Custom setup →**. A ready-made setup fills in the first steps and skips to **World**.
- Then **Server type**, **Minecraft version**, **Mods** (only for a server type that runs them) and **World**.
- The last step, **Settings**, has **Your Minecraft name** (it goes on the whitelist, so you can join your own server), the Minecraft EULA and **Create my server**.

- A bar at the top shows which step you're on.
- **Next →** opens the next step. A finished step folds to one line with your choice and **Edit**. **Back** goes back.
- Don't want the guide? **Show all options** shows the whole page, and the guide isn't shown again.

When the server is made, its **Friends** page opens with three tips. Each one stays until you press **Got it**:

- **Works on any network** (next to playit.gg): how friends who aren't on your Wi-Fi get in.
- **Send to friends** (over the invite links): what to send them.
- **Help for this page:** **Help** at the top, or **F1**, opens the help for the page you're on.

To run the guide again: **Help → Guide me**, or **🧭 Guided setup** on the **Servers** page.

← [What it can and can't do](What-it-can-and-cant-do) · [Creating a server](Creating-a-server) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
