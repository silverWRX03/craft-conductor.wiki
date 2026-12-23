# Joining a friend's server

Someone sent you an invite link to their Minecraft server. Craft Conductor sets up your Minecraft with the right version and mods, and adds the server to it.

![The invite page your friend opens](images/invite-page.png)

![Craft Conductor setting up Minecraft on your friend's computer](images/friend-setup.png)

#### Join

1. Click the invite link. On the page it opens, press **Download Craft Conductor** (it picks your computer's version).
2. Open the file you downloaded. Craft Conductor finds your invite by itself and checks it's really your friend's server. If it asks, press **Copy the invite** on the invite page and paste it in.
3. Tick your launchers: the Minecraft Launcher, Prism Launcher, the Modrinth App or CurseForge. The ones on your computer are already ticked.
4. Choose how much memory Minecraft gets.
5. Add extras if you like (see **Make it yours** below), then press the button to set it up.
6. In your launcher, pick the server's name and press **Play**. On Minecraft 1.20 and newer it joins straight away; otherwise it's in your multiplayer list.

Craft Conductor never asks for your Microsoft password: your launcher signs you in.

> Windows says it "protected your PC"? Choose **More info → Run anyway**. See also **If Windows or your Mac blocks it** under **Getting started**.

#### On a Mac, the first time

A double-click doesn't open it the first time, because it isn't notarized by Apple. The invite page shows the line below too:

Open **Terminal** (Applications → Utilities) and run:

```sh
cd ~/Downloads
chmod +x craft-conductor-join-macos-arm64
xattr -d com.apple.quarantine craft-conductor-join-macos-arm64
./craft-conductor-join-macos-arm64
```

When Craft Conductor asks for your invite, press **Copy** next to it on the invite page and paste it in.

After that, double-clicking the file works.

#### Make it yours (optional)

- Add **shaders**, **resource packs** or **more mods** that only run on your computer. Each opens a browser like the server's: search, tick what you want, and press **Add selected**.
- Shaders bring what they need to run (Iris, or Oculus on Forge). Mods bring the mods they need, listed under them.
- **More mods** only lists mods that run on your computer alone: the server's own mods come with the download already.

#### Where it goes

- Each launcher gets its own copy, in a folder of its own. Your other worlds and installations aren't touched.
- Prism Launcher's copy goes in Prism's instances folder, also if you moved it in Prism's **Settings → Launcher → Folders**.
- The Modrinth App gets a `.mrpack` file to import. CurseForge gets a `.zip` (**Create Custom Profile → Import**).

#### When the server updates

- Click the invite link again and press **Open in Craft Conductor**. Or open Craft Conductor and press **Update** next to the server under **Servers you've joined**.
- **Update** starts with the launchers you set the server up in ticked.
- Craft Conductor checks your servers when it opens, and marks the ones that **changed** (a new Minecraft, different mods, a newer modpack or a new address), so you know when to update.
- Mods you downloaded by hand are your own files, so Craft Conductor doesn't delete them. When the server doesn't use one any more, the page names the old file at the end: delete it from the mods folder yourself.
- If some of your extras don't work on the new Minecraft yet, it tells you first. **Continue** removes those mods and switches those shaders or resource packs off (you can switch them back on, but the game may crash). **Cancel** keeps everything as it is, but you can't join the updated server until you continue.

#### Good to know

- **Already have Craft Conductor?** On the invite page, press **Open in Craft Conductor** (Windows and Linux). On a Mac, press **Copy the invite** and open Craft Conductor.
- **Opening Craft Conductor without a link** starts at **Servers you've joined**. Once a server is set up, **← Servers you've joined** goes back to the list.
- **Two servers with the same name** (two friends who both kept "A Minecraft Server"): the page asks you to name the new one, and suggests "A Minecraft Server (2)". Your launchers, the multiplayer list, **Servers you've joined** and the page itself (its heading and what to pick in your launcher) show that name, and updates keep it.
- **The server has a whitelist?** The setup page shows **Ask to be let in**: type your Minecraft name and press it. The owner lets you in with one click.
- **Closed the page by mistake?** Craft Conductor keeps going. Open it again (or press **Open in Craft Conductor** on the invite page) and the page comes back. While it's setting Minecraft up, your browser asks before closing the tab.
- **Another language?** The invite page and the joining page follow your browser's language. Pick another at the bottom of either page.

#### If something goes wrong

- **"Paste your invite" or "This invite link isn't complete":** the app you opened the link in cut it short (the invite is the long part after the `#`). Copy the whole link again (in Discord: right-click it → **Copy Link**), paste it in the box and press **Open invite**.
- **"The server's owner is fixing its mods":** Minecraft wouldn't start with the server's mods, so setup waits until the owner fixes them. Try again later: the same invite works.

← [Playing with friends](Playing-with-friends) · [Remote access and phones](Remote-access-and-phones) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
