# Creating a server

Go to **New server**. One step at a time:

![New server](images/new-server.png)

![The mod browser](images/mod-browser.png)

![World generation & map preview, with landmarks](images/map-preview.png)

**Quick start (optional).** Ready-made starting points fill the form in for you; change anything afterwards:

- **Vanilla Minecraft with friends:** Vanilla, the newest version, and a download for your friends.
- **Smooth survival:** Fabric with performance mods (Lithium, FerriteCore, Krypton): less lag, the same game.
- **New lands to explore:** Fabric with Terralith (new biomes made of vanilla blocks) and performance mods.
- **Plugins (Paper):** a Paper server to add plugins to.
- **A modpack:** opens Modrinth's modpacks.

The mods in these run on the server only, so friends join with plain Minecraft. Memory is set for the kind of server, within what this computer has.

**1. Server type.** Fabric, NeoForge, Forge and Quilt run mods; Paper runs plugins (Spigot/Bukkit ones too); Purpur is Paper with many more gameplay settings and runs the same plugins; Vanilla is plain Minecraft.

**2. Minecraft version.** "Newest version your mods support" is recommended: the server upgrades only once every mod supports the next Minecraft (a "forever server"). Picking a specific version keeps it on that version (mods still update). Tick "Show beta versions" to try snapshots and pre-releases (worlds opened in them can't go back).

**3. Mods** (or plugins):

- **Download mods** opens the mod browser beside the form: search Modrinth and CurseForge, read a mod's page on the right, tick the ones you want, and press **Add selected mods**. Mods that need other mods bring them along.
- **The results keep coming as you scroll:** the first 20 show straight away, and the next 20 load in the background while you're still reading, so the list rarely makes you wait. What you ticked, the mod open on the right and where you were in the list stay put. **Loading more…** at the bottom means the network is slow; **Couldn't load more** has **Try again**; **That's everything** is the end of the search. With a keyboard, Tab through the results (the next ones load as you go) or press **Load more** at the bottom. Results with no build for your Minecraft version are left out and counted at the top ("5 result(s) hidden"); if page after page has nothing to show, the list stops and offers **Keep looking**. A search goes 10,000 results deep at most. Changing the words, filters, sort, source or Minecraft version starts again from the top. The same goes for **Mods for players** on the Friends page.
- **Runs on** narrows Modrinth mods by where they run: server-side and both (the default for a server), server-side only, or both. Tags show where each one runs.
- "Also show mods with only alpha/beta builds" includes less stable mods, with a warning.
- **Local files** adds `.jar` files from your computer. **Modpacks** builds the whole server from a Modrinth modpack.
- **Required** mods decide which Minecraft version the server starts on; every mod holds back upgrades until it supports the new version.
- **Test these mods** checks they work together before you create the server.

**4. World.** A new world (seed, type, structures, hardcore), or **Import a world**: a singleplayer save or a world `.zip` from any Java version. Files in a `.zip` that would land outside the world's folder, or that Windows can't have (like `NUL` or a name with `:`), are left out, and so are links (shortcuts) in a singleplayer save; the activity log says which. A world bigger than the free disk space is refused before anything is written.

**World generation & map preview** (under the new world's settings) slides open beside the form:

- **World generation mods** lists Modrinth's world-generation mods (or plugins) that work with your server type and Minecraft version. Ticking one adds it to the server's mods (with what it needs); unticking removes it.
- A release mod may need a library that only publishes beta or alpha builds. Craft Conductor names those required libraries and asks before allowing early builds for that mod and its dependencies. Declining leaves the incompatibility visible; it does not silently omit the required library.
- Type a **seed** (or press 🎲 for a random one), pick the world type and a map size, and press **Preview map**. Craft Conductor makes the world in a private server on this computer (nobody can join it), with all the mods you've picked, the mods they need, and the Chunky mod to generate the area (the line under the list counts them, and the progress names them), then draws it from above: north is up, one pixel is one block, and ★ is the spawn point. Point at the map to see the coordinates and the biome there.
- **Landmarks:** villages, pillager outposts, temples, woodland mansions, ocean monuments, igloos, witch huts, shipwrecks, ruined portals, ancient cities, trail ruins, trial chambers and the like are marked on the map with a symbol (point at one for its name and coordinates), including a world-generation mod's own structures. The **Landmarks** list under the map counts them and gives each one's coordinates; on the map you can move around, pick one to go there. **Show them on the map** hides or shows the symbols. Mineshafts and buried treasure (underground, and everywhere) aren't shown; strongholds are.
- **Move around the map:** drag it to move, and scroll (or press **+** and **−**) to zoom, from 4 pixels a block out to 32 blocks a pixel. **⌖ Back to spawn** brings you back. Where the land hasn't been made yet the map is checkered; press **Make this area** and the private server makes the land in view (it asks first when that takes more than a minute), or tick **Keep making the map as I move** and it makes the land as you go. The private server stays on while you explore, and stops by itself after five minutes of not being needed.
- It takes a minute or two the first time (Minecraft and the mods are downloaded) and less for the next seeds with the same mods. Bigger maps and heavy mods take longer; **Stop** cancels it. You can close the panel and carry on: the map is there when you come back.
- **Earlier maps** keeps the seeds you've looked at; **Use this seed** makes one the server's seed.
- **Compare 10 seeds** makes maps of 10 random seeds one after another, with the same mods, so you can pick the one you like (lots of ocean, a big mountain range, a biome you're after). It asks first: it takes a while (each map is a new world) and the computer works hard meanwhile. The maps appear side by side as they're made; press one to look closer and **Use this seed**. **Stop comparing** keeps the maps made so far, and **← Back to the seeds compared** returns to them.
- Maps need Minecraft 1.18 or newer, and aren't available for modpacks or imported worlds. Vanilla servers are previewed with Fabric, which makes exactly the same worlds.
- If a map can't be made, it says why (when the private server crashed, which mod it blames). Its server's log is kept as `last-failed.log` in the `previews` folder of Craft Conductor's own folder (`.craft-conductor`) until Craft Conductor restarts.

**5. Settings.** The server's name (shown in the multiplayer list), max players, difficulty, game mode, memory and port. Above 16 GB of memory, Craft Conductor offers **Aikar's flags** (tuned garbage collection that avoids lag spikes). **Advanced settings** has the rest of Minecraft's server settings. The whitelist starts **off** (anyone with the address can join) until you turn it on.

**Friends (optional).** Tick "Make a download for my friends" to get an invite for them. **Set up now** opens the mod browser for mods for players' computers (a minimap, JEI...), and **Local files** adds your own. Mods your server's mods need on players' computers are added by themselves. A mod that runs on both sides ("server + client" in the browser) is also added to the server's mods, with the mods it needs, and a message says so ("X also runs on the server, so it was added there too, with Y"); the list shows it as **also on the server**. Removing it from the list asks whether to remove it from the server too. Mods that only run on players' computers stay with the players.

**Almost done.** Accept the Minecraft EULA and press **Create my server**. Craft Conductor downloads Java, the loader, Minecraft and the mods, then checks the server starts. The progress stays on the page, and the lower part of the screen shows how to open your router for friends outside your home. When it's ready, the server's Dashboard (or its Friends page) opens.

If setup fails, the page says why and where the detailed report is saved; change your choices and try again.

### On another computer (Linux, over SSH)

A spare PC, a home server or a Raspberry Pi 4/5 (64-bit) can run your servers without a screen. On **New server**, under **Or on another computer** (at the bottom of the page, at any step), choose **Install on a Linux computer**, type its address (e.g. `192.168.1.50`) and a normal user name on it (not root), and press **Connect with SSH**. A terminal opens: type that computer's password when SSH asks (the first time, answer `yes` to trust it). Craft Conductor never sees the password. When it finishes, it shows that computer's control panel address and a one-time password; open it and choose your own password. See also the [headless guide](https://github.com/silverWRX03/craft-conductor/blob/main/docs/headless.md) and [Docker](https://github.com/silverWRX03/craft-conductor/blob/main/docs/docker.md).

![Install on a Linux computer or rented server (SSH)](images/ssh-install.png)

**A rented server (a VPS)** works the same way: type its internet address, and Craft Conductor ticks **It's a rented server on the internet**. Its control panel then stays private (on the server only) and you reach it through SSH: **🔐 Open an SSH tunnel** (keep the window open), then **Open its control panel** (`http://localhost:8775/`). Open the Minecraft port in the server's firewall (the page shows the command). The [rented servers guide](https://github.com/silverWRX03/craft-conductor/blob/main/docs/rented-server.md) covers what to rent, firewalls and keeping it safe.

← [Getting started](Getting-started) · [Messages](Messages) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
