# Creating a server

Go to **New server**. It has two tabs: **Quick start** (a ready-made server in a few clicks) and **Custom setup** (choose everything yourself).

![New server](images/new-server.png)

![The mod browser](images/mod-browser.png)

![World generation & map preview: a clean map, points of interest hidden](images/map-preview.png)

![Mods to download by hand: a link for each, and the box to drop them on](images/manual-downloads.png)

![Saved somewhere else? Choose the folder… opens a folder browser](images/folder-browser.png)

#### Quick start

Pick a starting point. It fills in the server for you, and you can create it straight away, or press **Customize version, mods or world →** to change anything:

- **Vanilla Minecraft with friends:** plain Minecraft, the newest version.
- **Smooth survival:** Fabric with performance mods (Lithium, FerriteCore, Krypton): less lag, the same game.
- **New lands to explore:** Fabric with Terralith (new biomes made of vanilla blocks) and performance mods.
- **Plugins (Paper):** a Paper server to add plugins to (add them in Custom setup).
- **A modpack:** opens the modpacks in the mod browser (see **Modpacks** below).

Their mods run on the server only, so friends join with plain Minecraft. The memory is set to suit the server, within what this computer has.

Right after a new Minecraft comes out, some of these mods may not have a version for it yet. The server then starts on the newest Minecraft they all support (step 2 says so), and moves up once they support the next one.

#### Custom setup, step by step

**1. Server type**

- **Fabric**, **NeoForge**, **Forge** and **Quilt** run mods.
- **Paper** runs plugins (Spigot and Bukkit ones too). **Purpur** is Paper with more gameplay settings.
- **Vanilla** is plain Minecraft.

**2. Minecraft version**

- **Newest release** is best for most servers. The server starts on the newest Minecraft its server type runs, then moves up only once every mod supports the next version.
- Pick a specific version to stay on it (mods still update).
- Tick **Show beta versions** to try snapshots and pre-releases. A world opened in one can't go back.
- Your mods never change the version or server type you pick. Craft Conductor finds builds of the mods for your choice, or tells you which one it can't find (see **When a mod can't be used** below).

> NeoForge and Forge can take a few days to support a new Minecraft. The note under the list says which version you'll get.

**3. Mods** (or plugins)

- **Download mods** opens the mod browser beside the form. Search Modrinth and CurseForge, read a mod's page on the right, tick the ones you want, and press **Add selected mods**.
- Mods that need other mods bring them along, from Modrinth or CurseForge. A mod found on both is installed once.
- **Runs on** narrows Modrinth mods by where they run (on the server, or on both the server and players' computers).
- **Local files** adds `.jar` files from your computer.
- **Required** mods must work on your Minecraft version, or the server isn't made. An optional mod that doesn't work is left out.
- **Test these mods** checks that they work together before you create the server.

The mod browser in detail:

- The results keep coming as you scroll. What you ticked, and where you were, stay put.
- Results with no build for your Minecraft version are hidden and counted at the top ("5 result(s) hidden"), and so are mods you already have ("2 already added, hidden").
- **Couldn't load more** has **Try again**. **That's everything** is the end of the search.
- With a keyboard, Tab through the results, or press **Load more** at the bottom.
- On a phone it fills the screen: the filters are under **Filters**, and **← Back to the list** closes a mod's page.
- Tick **Also show mods with only alpha/beta builds** to include less stable mods (with a warning).

**4. World**

- A new world: a seed, the world type, structures, and hardcore if you like. See **World generation & map preview** below.
- Or **Import a world**: a single-player save, or a world `.zip`, from any Java version.

Importing a world, Craft Conductor checks it first:

- A world that's open in Minecraft is refused until you choose **Save and Quit to Title** there (or close Minecraft).
- A world bigger than the free disk space is refused before anything is written.
- **A world from a newer Minecraft** than the server's could lose what the newer version added. The **World** card offers **Use Minecraft …** (the world's version), **Choose another world** or **Import anyway**.
- **A world played with mods** this server won't have loses their blocks and items. The **World** card says which: add them on the Mods card, **Choose another world**, or **Use it anyway**.
- Files that would land outside the world's folder, or that Windows can't have (like `NUL` or a name with `:`), are left out. The activity log says which.

**5. Settings**

- The server's name (shown in the multiplayer list), max players, difficulty, game mode, memory and port.
- Above 16 GB of memory, Craft Conductor offers **Aikar's flags** (Java settings that avoid lag spikes).
- **Advanced settings** has the rest of Minecraft's server settings.
- **Friends outside your home** picks how friends who aren't on your Wi-Fi join (see **Friends outside your home**).
- The whitelist starts **on** when the internet can reach the server. **Your Minecraft name** puts you on it, so you can join. With **Only friends at home**, it starts **off**.

**Where each mod goes**

- Every mod in the list has a tag: **Both** (the server and friends' games), **Server** or **Players** (friends' games only). Craft Conductor sets it; press the tag to change it.
- Mods that your server's mods need on players' computers are added by themselves.
- Every server gets an invite link for friends (see **Friends: playing with friends**).

#### Create it

Accept the Minecraft EULA and press **Create my server**. Craft Conductor downloads Java, Minecraft, the server type and the mods, then starts the server once to check it works.

- The page lists each step and ticks it off: **Getting Java**, **Downloading the mods**, **Downloading the Minecraft server**, **Starting the server once to check it works**.
- Below it, the page shows how to open your router for friends outside your home.
- When it's ready, the server's **Dashboard** (or its **Friends** page) opens.
- Some modpacks bring their own server settings, and those count over the ones on the setup page: the difficulty, the port, the seed. A message then lists each one that's different, with both values, and **Server settings** takes you there to change them. If you leave the setup page before the server is done, the message comes when you next open the server in the same browser. Your whitelist choice always stays, and so does your port when the modpack's is already used here. The message also says when the modpack turns the account check (online mode) off, because anyone can then join with any name. A server keeps its own settings for remote control (RCON) and its own lists of operators, whitelisted and banned players.

**If it fails**, the page says why, and where the full report is saved. Change your choices and try again: setup comes back with all of them, also after Craft Conductor was closed in between. A world you chose to import is still chosen, and data packs a modpack brings for the world go into yours. Take the modpack off, or pick another one, and everything it brought goes too: its settings, scripts and mods, except files you've changed since, and its own world and data packs. The server gets a new world, or yours without them. A world you copied into the server's folder by hand is never written over: when another one goes there, yours is kept beside it (`world-old`), and a message says so. A data pack or another file that you put in the world's folder goes into the world you pick next; when that one has a file of the same name, yours is kept beside it (as `mine.zip.old`), and that's said too. Any other file of yours with the same name as one of the modpack's is kept too (as `a.toml.old`), and gets its own name back when you take the modpack off and try again. When a mod seems to be one that only players run, setup says why it stopped the server, and you choose: **Move … to players' mods** (your friends still get it) or **Leave … out** (nobody does).

#### Will the mods start together?

After each change to the mods, Craft Conductor downloads them and looks inside each file the way Fabric, Forge and NeoForge do: does every mod have the mods (and versions) it needs?

- While it checks, **Create my server** waits ("Checking that the mods start together…").
- When something wouldn't start, **Manage Mods** glows and the page goes to it. The mod's row is red and says what's wrong, for example "Iris 1.11.4 needs Sodium any 0.9.x version, but Sodium 0.8.9 is the one there."
- Fix it with the version that works when there is one (**Use Iris 1.10.9**), **Change version** or **Remove**.
- A modpack's own mods aren't checked (its maker did that), unless you took some of them out: then the whole pack is checked, so a mod that needs one you took out is flagged before **Create my server**. Mods you add on top are always checked.

#### When a mod can't be used

Craft Conductor looks for each mod (and each mod it needs) on Modrinth and on CurseForge. If only the other site has a build for your choice, it comes from there, and its row says **from CurseForge** (or **from Modrinth**).

If neither site has one, **Manage Mods** glows orange, and the mod's row says **Dependency unavailable** (or **No Forge build for Minecraft …** for the mod itself), and which mod needs it. Craft Conductor never changes your server type or Minecraft version by itself. Instead, the row offers what would work:

- **Use NeoForge** (or **Use Fabric** …): another server type that has the mod.
- **Stay on Forge: use its datapack:** when the mod has a datapack build, it goes in the world instead. A datapack needs no other mods, and players don't need it.
- **Use Minecraft …:** another Minecraft version that works. It asks first, then checks your other mods again.
- **Choose another Minecraft version**, or **Remove** the mod.

**Changing the server type or Minecraft version** checks your mods again. If one can't be used, the page goes to **Manage Mods** and the button glows until you open it. **What changed** at the top says which mods came or went, and why.

#### Modpacks

1. Press **Modpacks** (or **A modpack** under Quick start), and pick **Modrinth** or **CurseForge** as the source. CurseForge needs an API key; the browser asks for one the first time.
2. Pick a pack, choose its version and press **Use this modpack**. A big pack takes a while to load.
3. Setup comes back with the pack's Minecraft version, server type, mods and configs.

- **The pack's mods stay at the pack's exact files**, so players on the real pack can join. Only a new version of the pack changes them. Mods you add yourself still update. **Change version** in Manage Mods can free a pack mod.
- **The server type stays at the pack's build** too (NeoForge 21.1.109, say), because a newer one can refuse players on the pack.
- **Manage Mods** lists the pack's mods, marked with its name. **Remove** leaves one out, with **Undo** for a few seconds. **‹ Back to setup** (or **Escape**) goes back.
- **Mods only players run** stay off the server and go in friends' download. A Modrinth pack says which ones they are. For a CurseForge pack, Craft Conductor compares it with the pack's official server pack, or asks Modrinth about each mod.
- **A Modrinth pack's mods from other sites** (GitHub or GitLab): the server downloads them by itself. Friends get a link to each, to download it themselves: the **Friends** page lists them under **What friends get**. To save your friends that, download the file and add it under **Players** on the Mods page: Craft Conductor then hands it to them with the rest.
- A mod with only beta or alpha builds gets the same kind of build the pack uses.
- **A pack mod that's gone from Modrinth** (its maker deleted it): the server gets the file the pack lists for it. Friends get that file too. If it can't be downloaded either, the server is set up without that mod, and the activity log names it (an update of the pack says so in its message). A pack is always set up on its own Minecraft version: if it can't be, setup says why and doesn't look for another version.
- **A failed setup opened again** keeps the pack's mods you removed.

#### World generation & map preview

Under the new world's settings, **World generation & map preview** opens beside the form. Look at a world before you make it:

1. Tick **World generation mods** if you like (they're added to the server's mods).
2. Type a **seed** (or press 🎲 for a random one), pick the world type and a map size.
3. Press **Preview map**. Craft Conductor makes the world in a private server on this computer (nobody can join it), with your mods, and draws it from above. North is up, one pixel is one block, and ★ is the spawn point.

- **Move around:** drag to move, and scroll (or press **+** and **−**) to zoom. **⌖ Back to spawn** brings you back.
- **A checkered area** is land that isn't made yet: press **Make this area**, or tick **Keep making the map as I move**.
- **Show Points of Interest** marks villages, temples, outposts, strongholds and the like (point at one for its name and coordinates). The first time for a world, it warns that this shows what players would normally find by exploring: **Keep Hidden** leaves the map clean.
- **Use this seed** makes a seed the server's. **Earlier maps** keeps the seeds you've looked at.
- **Compare 10 seeds** makes maps of 10 random seeds side by side, so you can pick the one you like. It takes a while, and the computer works hard meanwhile. **Stop comparing** keeps the maps made so far.
- The first map takes a minute or two (Minecraft and the mods are downloaded); the next ones are quicker. **Stop** cancels it.
- Maps need Minecraft 1.18 or newer, and aren't made for modpacks or imported worlds.
- If a map can't be made, it says why. The private server's log is kept as `last-failed.log` in the `previews` folder of Craft Conductor's own folder (`.craft-conductor`) until Craft Conductor restarts.

#### Mods you download by hand

Some CurseForge authors don't let other apps download their mods. When your server needs one, **Manage Mods** glows and lists them: "The owners of these mods require you to download them directly from CurseForge."

1. Press **Download from CurseForge ↗** next to each mod. It starts the download of the exact file the server needs.
2. Craft Conductor finds the files in this computer's Downloads folder by itself, and marks each one **✓ loaded**. (Or press **Load downloaded mods** to pick them yourself.)
3. **Create my server** waits until they're all in.

- **Saved somewhere else?** Press **Choose the folder…**, open the folder, then press **Always look here** or **Just this time**. **Craft Conductor settings → Folders** lists the folders it looks in.
- **On a phone or another computer**, files download to that device: press **Load downloaded mods** or drag the files onto the section.
- Craft Conductor only looks for the files it's waiting for, by name, and keeps a file only when it matches CurseForge's checksum. A file with the right name but other contents is marked **wrong file**: download it again.
- For a server that's already made, a panel opens with a **Download ↗** link for each mod. Drag the files onto **Drag mods that were downloaded here** at the bottom of the panel. The Updates page's **Manual downloads needed** card opens the same panel (**Download them by hand**).
- While a new server is being made, setup waits for them ("Waiting for 2 mod(s) to be downloaded by hand") and carries on by itself once they're in. **Stop setting up** stops it instead.

### On another computer (Linux, over SSH)

A spare PC, a home server or a Raspberry Pi 4 or 5 (64-bit) can run your servers without a screen.

![Install on a Linux computer or rented server (SSH)](images/ssh-install.png)

1. On **New server**, open the **Headless install** tab.
2. Type its address (for example `192.168.1.50`) and a normal user name on it (not root), and press **Connect with SSH**.
3. A terminal opens: type that computer's password when SSH asks (the first time, answer `yes`). Craft Conductor never sees the password.
4. When it finishes, it shows that computer's control panel address and a one-time password. Open it and choose your own password.

See also the [headless guide](https://github.com/silverWRX03/craft-conductor/blob/main/docs/headless.md) and [Docker](https://github.com/silverWRX03/craft-conductor/blob/main/docs/docker.md).

**A rented server (a VPS)** works the same way: type its internet address, and Craft Conductor ticks **Rented VPS (keep control panel private behind SSH tunnel)**. Its control panel stays private, and you reach it through SSH: press **🔐 Open an SSH tunnel** (keep the window open), then **Open its control panel**. Open the Minecraft port in the server's firewall (the page shows the command). The [rented servers guide](https://github.com/silverWRX03/craft-conductor/blob/main/docs/rented-server.md) covers what to rent, firewalls and keeping it safe.

← [Getting started](Getting-started) · [Messages](Messages) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
