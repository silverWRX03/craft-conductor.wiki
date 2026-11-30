# Getting started

Before installing, explore the [project website](https://silverwrx03.github.io/craft-conductor/). Choose **Try the demo** or **Download** in its sidebar (under **Menu** on a phone). **What it does** shows six screenshots: use the arrows or the dots to browse, or Left/Right and Home/End while the carousel has keyboard focus. Each picture's title and description appear below it; the pictures only change when you choose. The video space on the homepage is a placeholder until a video is available.

![Signing in the first time](images/sign-in.png)

![Choosing your own password](images/choose-password.png)

![Then, once: where to keep your servers, backups and exports](images/choose-folders.png)

1. Download Craft Conductor for your computer from the [releases page](https://github.com/silverWRX03/craft-conductor/releases/latest): Windows, Mac (Apple silicon) or Linux.
2. Open it. On Windows, if SmartScreen says it "protected your PC", choose **More info → Run anyway** (Craft Conductor isn't code-signed). If **Smart App Control** blocks it instead, there's no Run anyway: see **Windows: Smart App Control** just below. On a Mac, the first time, see **On a Mac** just below.

**Windows: Smart App Control.** Newer Windows 11 PCs can have Smart App Control on, which blocks programs that aren't code-signed, with no button to run them anyway. Until Craft Conductor is code-signed, the way through is: open **Windows Security → App & browser control → Smart App Control settings**, turn it **Off**, open the Craft Conductor file, then turn Smart App Control back **On** the same way. This is a temporary workaround: once Craft Conductor's downloads are code-signed, Windows will run them without it. (Older versions of Windows 11 can't turn Smart App Control back on without reinstalling Windows; on those, use another computer instead of turning it off.)
3. Craft Conductor opens in your browser. Until you've made a server, the downloaded program first offers to set up your Minecraft for a friend's server (**Join a friend's Minecraft server**): to run your own, press **Run my own server** under **Or run a Minecraft server of your own**, and the control panel opens in a new tab. Read and accept the notice (what Craft Conductor does and doesn't do).
4. Sign in with the password `PASSWORD` (in capitals). Craft Conductor asks you to choose your own right away: a password, or a 4–8 digit PIN. A PIN only works in a browser on the server's own computer. Under the boxes, **Your password needs** lists what it must have and ticks each one off as you type: a password needs 4 or more characters (and can't be `PASSWORD`), a PIN 4 to 8 digits, and both boxes must match. To use Craft Conductor from your phone or another computer, the password must be **strong**: 12 or more characters, with an uppercase letter, a lowercase letter and a special character (like ! ? # %). With remote access on, that's what the list asks for.
5. Craft Conductor then asks once **Where should Craft Conductor keep your files?**: **Servers** (worlds, mods and settings), **Backups** and **Exports** (servers packed to move to another computer), each with where it goes now. To keep one somewhere else (another drive, say), press its **Change…**: a folder browser of this computer opens, where **New folder…** makes one (in a browser on that computer, **Browse…** opens the computer's own folder picker instead); then **Use this folder**. **Use these folders** saves them (see **Where Craft Conductor keeps things**). You can change them later in **Craft Conductor settings → Folders**.

**On a Mac:** macOS blocks apps from the internet that aren't notarized, so the first time, open **Terminal** and run:

```sh
cd ~/Downloads
chmod +x craft-conductor-macos-arm64
xattr -d com.apple.quarantine craft-conductor-macos-arm64
./craft-conductor-macos-arm64
```

After that, double-clicking it works.

Servers run while Craft Conductor runs. **Closing the browser tab doesn't stop Craft Conductor**: your servers keep running, and anything Craft Conductor is doing (creating a server, an update) carries on. Open Craft Conductor again from its icon to come back to the control panel. **Quit** (at the bottom of the menu) stops everything cleanly.

If closing the tab would lose something that only lives in the page (an upload on its way, settings or a config file you haven't saved, a New server form you've started, mods picked but not added, a mod test's report), your browser asks first ("Leave site?").

> Joining a friend's server rather than running your own? See **For friends: joining a server** below.

### The guided setup

The first time you use Craft Conductor, before you have a server, the **New server** page opens one step at a time: **Quick start** (a ready-made setup, or **Custom setup →**), then **Server type**, **Minecraft version**, **Mods** (for a server type that runs them), **World** and **Settings**, the same choices as everyone else's New server page. A bar at the top says which step you're on. **Next →** opens the next one; a finished one folds to a line with your choice and **Edit**, and **Back** goes back. A ready-made setup fills in the first steps and goes straight to **World**. The last step has **Your Minecraft name** (it goes on the whitelist, so you can join your own server), the Minecraft EULA and **Create my server**. Don't need it? **Show all options** shows the whole page as usual, and the guide isn't shown again.

![The guided setup: New server one step at a time](images/guided-setup.png)

Once the server is made you're on its **Friends** page, as always, with two hints until you press **Got it** on each: **Works on any network**, next to playit.gg under **Friends outside your home** (how friends who aren't on your Wi-Fi get in), and **Send to friends**, over the invite links. Start the guide again any time: **Help → Guide me**, or **🧭 Guided setup** on the Servers page.

← [What it can and can't do](What-it-can-and-cant-do) · [Creating a server](Creating-a-server) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
