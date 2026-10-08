# Creating a server

Go to **New server**. One step at a time:

![New server](images/new-server.png)

![The mod browser](images/mod-browser.png)

![World generation & map preview: a clean map, points of interest hidden](images/map-preview.png)

![Mods to download by hand: a link for each, and the box to drop them on](images/manual-downloads.png)

**Quick start (optional).** Ready-made starting points fill the form in for you; change anything afterwards:

- **Vanilla Minecraft with friends:** Vanilla, the newest version, and a download for your friends.
- **Smooth survival:** Fabric with performance mods (Lithium, FerriteCore, Krypton): less lag, the same game.
- **New lands to explore:** Fabric with Terralith (new biomes made of vanilla blocks) and performance mods.
- **Plugins (Paper):** a Paper server to add plugins to.
- **A modpack:** opens the modpacks in the mod browser (Modrinth or CurseForge).

The mods in these run on the server only, so friends join with plain Minecraft. Memory is set for the kind of server, within what this computer has.

**1. Server type.** Fabric, NeoForge, Forge and Quilt run mods; Paper runs plugins (Spigot/Bukkit ones too); Purpur is Paper with many more gameplay settings and runs the same plugins; Vanilla is plain Minecraft.

**2. Minecraft version.** "Newest release" is recommended: the server is made on the newest Minecraft its server type runs (the note under the list says which; NeoForge and Forge can take a few days to support a new Minecraft), then upgrades only once every mod supports the next Minecraft (a "forever server"). Picking a specific version keeps it on that version (mods still update). Tick "Show beta versions" to try snapshots and pre-releases (worlds opened in them can't go back).

The version and server type you pick are what the server is made on. Your mods never change them: Craft Conductor finds builds of the mods for your choice, or tells you which one it can't find (see **When a mod can't be used** below).

**3. Mods** (or plugins):

- **Download mods** opens the mod browser beside the form: search Modrinth and CurseForge, read a mod's page on the right, tick the ones you want, and press **Add selected mods**. Mods that need other mods bring them along, from Modrinth or CurseForge: a mod a CurseForge mod needs can come from Modrinth when only Modrinth has a build for your Minecraft version and server type, and the other way round. A mod found on both is installed once.
- **The results keep coming as you scroll:** the first 20 show straight away, and the next 20 load in the background while you're still reading, so the list rarely makes you wait. What you ticked, the mod open on the right and where you were in the list stay put. **Loading more…** at the bottom means the network is slow; **Couldn't load more** has **Try again**; **That's everything** is the end of the search. With a keyboard, Tab through the results (the next ones load as you go) or press **Load more** at the bottom. Results with no build for your Minecraft version are left out and counted at the top ("5 result(s) hidden"); if page after page has nothing to show, the list stops and offers **Keep looking**. A search goes 10,000 results deep at most. Changing the words, filters, sort, source or Minecraft version starts again from the top. The same goes for **Mods for players** on the Friends page.
- **Runs on** narrows Modrinth mods by where they run: server-side and both (the default for a server), server-side only, or both. Tags show where each one runs.
- "Also show mods with only alpha/beta builds" includes less stable mods, with a warning.
- **Local files** adds `.jar` files from your computer. **Modpacks** builds the whole server from a Modrinth or CurseForge modpack (see **Modpacks** below).
- **Required** mods must work on the Minecraft version you picked for the server to be made; an optional one that doesn't is left out. Every mod holds back upgrades until it supports the new version.
- **Test these mods** checks they work together before you create the server.

**When a mod can't be used.** If a mod you picked, or a mod it needs, has no build for your Minecraft version and server type on CurseForge or Modrinth, the mod's row says **Dependency unavailable** (or **Not available for Minecraft …** when it's the mod itself), and which mods need which: for example "Biomes O' Plenty requires GlitchCore, but no compatible GlitchCore release was found for Minecraft 1.21.2 using NeoForge. Craft Conductor checked CurseForge and Modrinth." Craft Conductor doesn't change your Minecraft version to make it work. When other versions appear to work, it names them, with a **Use Minecraft …** button for each (it asks first, then checks your other mods again for that version). **Choose another Minecraft version** takes you to the list, and **Remove** takes the mod out. If you press **Create my server** anyway, a required mod that can't be used stops the server from being made, and the page says why, the same way.

**Modpacks.** **Modpacks** (or **A modpack** under Quick start) opens the mod browser on modpacks. Pick **Modrinth** or **CurseForge** as the source (CurseForge needs an API key; the browser asks for one the first time). Pick a pack, choose its version and press **Use this modpack**. The browser stays open while the pack loads ("Loading modpack…"; a big pack takes a while), then setup comes back with it: the server gets the pack's Minecraft version, mod loader, mods and configs, and stays on that Minecraft version (mods still update). **Manage Mods** lists the pack's mods, marked with its name; **Remove** leaves one out. Like the mod browser, Manage Mods slides over the page; the **‹ Back to setup** bar on its left (or **Escape**) goes back.

- A Modrinth pack says which of its mods only run on players' computers, and those stay off the server.
- A CurseForge pack doesn't say. When its author publishes an official server pack, Craft Conductor looks at which mods that server pack has: the pack's other mods only run on players' computers, so they go in your friends' download instead of on the server (they appear under **Manage Friends Mods**, marked with the pack's name, and leave again if you pick another pack). Without a server pack, every mod goes on the server; if it won't start, remove the mods that are only for players.
- A pack's mod that only has beta or alpha builds (common for older Minecraft versions) gets the same kind of build the pack uses.
- Some CurseForge mods have to be downloaded by hand (see **Mods you download by hand** below).

**4. World.** A new world (seed, type, structures, hardcore), or **Import a world**: a singleplayer save or a world `.zip` from any Java version. Files in a `.zip` that would land outside the world's folder, or that Windows can't have (like `NUL` or a name with `:`), are left out, and so are links (shortcuts) in a singleplayer save; the activity log says which. A world bigger than the free disk space is refused before anything is written.

**World generation & map preview** (under the new world's settings) slides open beside the form:

- **World generation mods** lists Modrinth's world-generation mods (or plugins) that work with your server type and Minecraft version, more of them as you scroll down (like the mod browser). Ticking one adds it to the server's mods (with what it needs); unticking removes it.
- A release mod may need a library that only publishes beta or alpha builds. Craft Conductor names those required libraries and asks before allowing early builds for that mod and its dependencies. Declining leaves the incompatibility visible; it does not silently omit the required library.
- Type a **seed** (or press 🎲 for a random one), pick the world type and a map size, and press **Preview map**. Craft Conductor makes the world in a private server on this computer (nobody can join it), with all the mods you've picked, the mods they need, and the Chunky mod to generate the area (the line under the list counts them, and the progress names them), then draws it from above: north is up, one pixel is one block, and ★ is the spawn point. Point at the map to see the coordinates and the biome there.
- **A clean map first:** the map shows the land and the spawn point, nothing else, so it doesn't give away what players would otherwise find by exploring.
- Maps are always made with villages, temples and other structures, so the land looks as Minecraft makes it; they stay hidden unless you show them (below). Whether the server's own world has them is **Villages, temples and other structures** on the **World** card. When that's off, the panel says so: the map still has them, the server's world won't.
- **Show Points of Interest** (under the map, off to begin with) marks villages, pillager outposts, temples, woodland mansions, ocean monuments, igloos, witch huts, shipwrecks, ruined portals, ancient cities, trail ruins, trial chambers and the like with a symbol (point at one for its name and coordinates), including a world-generation mod's own structures. The **Points of interest** list under it counts them and gives each one's coordinates; on the map you can move around, pick one to go there. Mineshafts and buried treasure (underground, and everywhere) aren't shown; strongholds are.
  - The first time for a world (a seed and world type), it warns that points of interest reveal what's normally undiscovered: in competitive speedrunning without a set seed that's an unfair advantage, and some Minecraft purists consider it a "soft cheat". **Keep Hidden** (the default) leaves the map clean; **Show Points of Interest** shows them, and you aren't asked again for that world until the page is reloaded. Every other seed starts hidden.
  - Unticking it removes the symbols at once. The world isn't made again either way: the land and the map stay as they are.
  - If they can't be loaded, the map still works, and a short note under it offers **Try again**.
- **Move around the map:** drag it to move, and scroll (or press **+** and **−**) to zoom, from 4 pixels a block out to 32 blocks a pixel. **⌖ Back to spawn** brings you back. Where the land hasn't been made yet the map is checkered; press **Make this area** and the private server makes the land in view (it asks first when that takes more than a minute), or tick **Keep making the map as I move** and it makes the land as you go. This choice is remembered on this browser when you leave the preview or reopen the page. The private server stays on while you explore, and stops by itself after five minutes of not being needed.
- It takes a minute or two the first time (Minecraft and the mods are downloaded) and less for the next seeds with the same mods. Bigger maps and heavy mods take longer; **Stop** cancels it. You can close the panel and carry on: the map is there when you come back.
- **Earlier maps** keeps the seeds you've looked at; **Use this seed** makes one the server's seed (and world type), leaving the World card's other settings as they are.
- **Compare 10 seeds** makes maps of 10 random seeds one after another, with the same mods, so you can pick the one you like (lots of ocean, a big mountain range, a biome you're after). It asks first: it takes a while (each map is a new world) and the computer works hard meanwhile. The maps appear side by side as they're made; press one to look closer and **Use this seed**. **Stop comparing** keeps the maps made so far, and **← Back to the seeds compared** returns to them.
- Maps need Minecraft 1.18 or newer, and aren't available for modpacks or imported worlds. Vanilla servers are previewed with Fabric, which makes exactly the same worlds.
- If a map can't be made, it says why (when the private server crashed, which mod it blames). Its server's log is kept as `last-failed.log` in the `previews` folder of Craft Conductor's own folder (`.craft-conductor`) until Craft Conductor restarts.

**5. Settings.** The server's name (shown in the multiplayer list), max players, difficulty, game mode, memory and port. Above 16 GB of memory, Craft Conductor offers **Aikar's flags** (tuned garbage collection that avoids lag spikes). **Advanced settings** has the rest of Minecraft's server settings. The whitelist starts **off** (anyone with the address can join) until you turn it on.

**Friends (optional).** Tick "Make a download for my friends" to get an invite for them. **Set up now** opens the mod browser for mods for players' computers (a minimap, JEI...), and **Local files** adds your own. Mods your server's mods need on players' computers are added by themselves. A mod that runs on both sides ("server + client" in the browser) is also added to the server's mods, with the mods it needs, and a message says so ("X also runs on the server, so it was added there too, with Y"); the list shows it as **also on the server**. Removing it from the list asks whether to remove it from the server too. Mods that only run on players' computers stay with the players.

**Almost done.** Accept the Minecraft EULA and press **Create my server**. Craft Conductor downloads Java, the loader, Minecraft and the mods, then checks the server starts. The progress stays on the page, and the lower part of the screen shows how to open your router for friends outside your home. When it's ready, the server's Dashboard (or its Friends page) opens.

If setup fails, the page says why and where the detailed report is saved; change your choices and try again.

**Mods you download by hand.** Some CurseForge authors don't let other apps download their mods. On **New server**, Craft Conductor looks for them as soon as you press **Use this modpack** or add CurseForge mods: when there are some, a message says so and **Manage Mods** gets a red dot. **Manage Mods** then starts with "The owners of these mods require you to download them directly from CurseForge.", a **Download from CurseForge ↗** link to each mod's page for the exact file the server needs, and **Load downloaded mods**, which opens a file picker on your Downloads folder (where the browser allows it). Pick the downloaded files (or drag them onto that part of the panel): each one is checked against CurseForge's checksum, so it doesn't matter what it's called, and marked **✓ loaded**. The rest of your mods are listed below. **Create my server** won't go ahead until they're all loaded ("The required mods for the modpack are not downloaded…"): load them, or remove the modpack or those mods.

For a server that's already made, when it needs one, a panel slides open on the right with each mod and a **Download ↗** link to its file on CurseForge. Download the files there, then drag them onto **Drag mods that were downloaded here** at the bottom of the panel (or click it to choose them; several at once is fine). Craft Conductor checks each file against CurseForge's checksum, so it doesn't matter what the file is called, and puts it with the server's mods; a file that isn't one of the mods waiting is refused, with why. While a new server is being created, setup waits for them ("Waiting for 2 mod(s) to be downloaded by hand", with **Download them** to open the panel again) and carries on by itself once they're all in; **Stop setting up** stops it instead. Later, when an update needs one, the Updates page's **Manual downloads needed** card opens the same panel (**Download them by hand**). Copying the files into the server's manual-downloads folder works too.

### On another computer (Linux, over SSH)

A spare PC, a home server or a Raspberry Pi 4/5 (64-bit) can run your servers without a screen. On **New server**, under **Or on another computer** (at the bottom of the page, at any step), choose **Install on a Linux computer**, type its address (e.g. `192.168.1.50`) and a normal user name on it (not root), and press **Connect with SSH**. A terminal opens: type that computer's password when SSH asks (the first time, answer `yes` to trust it). Craft Conductor never sees the password. When it finishes, it shows that computer's control panel address and a one-time password; open it and choose your own password. See also the [headless guide](https://github.com/silverWRX03/craft-conductor/blob/main/docs/headless.md) and [Docker](https://github.com/silverWRX03/craft-conductor/blob/main/docs/docker.md).

![Install on a Linux computer or rented server (SSH)](images/ssh-install.png)

**A rented server (a VPS)** works the same way: type its internet address, and Craft Conductor ticks **It's a rented server on the internet**. Its control panel then stays private (on the server only) and you reach it through SSH: **🔐 Open an SSH tunnel** (keep the window open), then **Open its control panel** (`http://localhost:8775/`). Open the Minecraft port in the server's firewall (the page shows the command). The [rented servers guide](https://github.com/silverWRX03/craft-conductor/blob/main/docs/rented-server.md) covers what to rent, firewalls and keeping it safe.

← [Getting started](Getting-started) · [Messages](Messages) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
