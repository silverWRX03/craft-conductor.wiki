# Playing with friends

On the server's **Friends** page, switch on "Make a download for friends". Then:

![Invite links on the Friends page](images/friends.png)

![Posting Java and Bedrock invites to Discord](images/discord-invite.png)

1. Copy an invite link and send it (by Discord, text or email). There's a **local link** for friends on your Wi-Fi and an **internet link** for everyone else. **Post to Discord** posts it for you.
2. Your friend clicks it, presses **Download**, and runs the file. Craft Conductor sets up their game (see the next section). Next time, the link opens their Craft Conductor directly.

For power users, **Advanced: invite codes and security** shows the raw invite codes (for `craft-conductor join <code>`).

**For friends outside your home:** press **Use my public IP** (or type your address under Craft Conductor settings → Connections → Sharing with friends), and forward two TCP ports on your router to this computer: the Minecraft port (25565 for the first server) and the friends' port (8766 unless you changed it).

- **Let Craft Conductor do it:** **Craft Conductor settings → Connections → Sharing with friends → Open the ports on my router by itself (UPnP)**. It's off until you switch it on, and it asks you first, because it makes your server reachable from the whole internet, not just your friends: anyone can try to connect, and a weakness in Minecraft or in a mod could put this computer at risk. While it's on, the page says so. Craft Conductor asks the router to forward each server's Minecraft port and the friends' port to this computer (never the control panel's port, or a server's RCON port), renews that while it runs, and takes the ports back when you switch it off or quit Craft Conductor. It shows which ports worked, your router's internet address, and warns when forwarding can't help (your provider shares one address between homes, called CGNAT, or there are two routers). **Check my setup** shows it too. Keep the whitelist on while it's on.
- **By hand:** many routers have UPnP switched off. The Help page has pictures; every router is different, so check its manual if you get stuck.

**What friends get:** the Minecraft version, mod loader and every mod that runs on players' computers (server-only mods are left out), plus the mods you add under **Mods for players**, a CurseForge modpack's mods that its server pack leaves out (see **Modpacks**), and the memory you choose for their Minecraft. Mods that server mods need on players' computers are added by themselves (a message says which and why).

**Will their Minecraft start?** Craft Conductor looks inside every mod file friends get, the way Fabric, Forge and NeoForge do when Minecraft starts, and checks that each mod has the other mods, and the versions of them, it says it needs. It checks again whenever their mods change. The mod sites don't always say: Modrinth may call a mod "server only" when a mod players get needs it (Terralith needs Lithostitched), or list a mod for a Minecraft version its own file says it isn't made for. When a server mod is what's missing, friends get it anyway. Anything else stops the invite: **The invite links are paused**, the links and **Post to Discord** are hidden, and **Manage Friends Mods** glows. There the mod's row is red, with a version that works when there is one ("Use Iris 1.10.9") and **Change version**. Friends who open a link sent earlier are told the server's owner is fixing its mods; once it's fixed, the same links work again. Players' mods the server doesn't run are downloaded once to look inside.

**Mods for players** land on the right side. A mod that only runs on players' computers (a minimap, say) stays in the friends' download. A mod that runs on both sides (a recipe viewer, for example) is also added to the server's own mods, with the mods it needs, resolved the same way as any server mod: a message says "X also runs on the server, so it was added there too, with Y", and the list marks it **also on the server**. If the server has no build of it for its Minecraft version, the message says why, and players still get it. When you **Remove** one from the list, Craft Conductor asks whether to remove it from the server too (**Cancel** keeps it there). If you remove it from the server, it then asks about the mods it needed there that are also in your friends' mods (**Cancel** keeps them for friends).

It works the other way too. A Modrinth mod you add to the server with the mod browser (or tick under **World generation & map preview** on New server) that runs on both sides goes in your friends' mods as well, with the mods it needs that also run on both sides: a message says "X also runs on players' computers, so it was added to your friends' mods too, with Y". It's added even while the friends' download is off (the message says so), so it's there when you switch it on. When you **Remove** such a mod from the server, Craft Conductor asks in one question whether to remove it, and the mods that went with it, from your friends' mods too (**Cancel** keeps them for friends). CurseForge doesn't say where its mods run, so CurseForge mods aren't added this way.

**How long links work.** Invite links are made to be shared (in a Discord channel, say), so they aren't single-use: everyone with the link can use it. Instead, a link stops working by itself after the time picked under **Links work for**: 1 day, 7 days (the usual), 30 days, or **Until I make new ones**. The page shows when the links stop, and **Post to Discord** says it in the message. Changing it starts the time again from now, and new links use it too. **Stop these links** stops them at once; **New links** makes new ones, and the old ones stop working. Once a link has stopped, nobody can set up with it any more; friends who already set up keep playing, but need a new link to update their game. Want only the people you know to play? Keep the whitelist on: a link lets friends download the setup and **ask to be let in**, and you decide.

**Security:** the link opens Craft Conductor's invite page on GitHub, and the invite itself is after the `#`, which browsers never send anywhere. Friends' Craft Conductor connects to your computer only over HTTPS, and only to your computer: the invite carries the fingerprint of your Craft Conductor's certificate, and anything else is refused. The Craft Conductor program itself always comes from GitHub, never from your server. The friends' port never gives access to the control panel.

### No port forwarding? playit.gg

If your router or internet provider doesn't let you forward ports, [playit.gg](https://playit.gg) can: its program runs on this computer and gives your server an address on the internet that friends join through.

**playit.gg is an outside service**, run by its own company, not by Craft Conductor. When playit.gg has problems, or its program isn't running on this computer, friends can't connect through it, however healthy your server is, and Craft Conductor can't fix that. Friends on your own network can still join with the Local link.

1. Download playit from playit.gg, run it, and claim it in your playit.gg account (it shows a link).
2. In playit.gg, add a **Minecraft Java** tunnel to this server's port (25565 unless you changed it). Put the address it gives you in the server's **Settings → playit.gg tunnel**.
3. For friends' downloads (the invite) from outside, add a **TCP** tunnel to the friends' download port (8766 unless changed) and put its address, with the port, in **Craft Conductor settings → Connections → Sharing with friends → No port forwarding? Use playit.gg**. Internet invites then use it.

With a tunnel set, the Dashboard shows **playit.gg tunnel**: Craft Conductor asks the server for its status through the tunnel, the way a friend's game does, and says whether it's **working**, whether it answers with a **different server** (point the tunnel at this server's port), or can't be reached. It also says if the playit program isn't running here, and links to playit.gg's status page. Craft Conductor checks every 5 minutes and notes in the activity (and on Discord, if set up) when the tunnel stops or starts working. **Check my setup** includes it too.

### Bedrock players (phones, tablets, consoles)

With Geyser enabled, **Post to Discord** also offers **Bedrock internet link** and **Bedrock local link**. Select either alongside the Java links, or post only Bedrock links. They open a page with the server address, Geyser port and instructions for adding the server in Bedrock; players don't need Craft Conductor. The internet option needs your public address and UDP port forwarding. Java and friends' download tunnels aren't used for Bedrock. Install Geyser before inviting players. Bedrock links contain the server address and port, so they do not expire or stop working when you replace the Java download links.

Friends playing Minecraft on a phone, a tablet, Windows (the Microsoft Store version) or a console can join a Fabric, Quilt, NeoForge, Paper or Purpur server through [Geyser](https://geysermc.org). On the Friends page, press **Let Bedrock players join**: Craft Conductor adds the Geyser and Floodgate mods from Modrinth and offers to install them now (the server restarts after the countdown). Bedrock players then use **Play → Servers → Add Server** with your address and the Bedrock port (19132 unless Geyser's config says otherwise), and sign in with their own Microsoft account; they don't need Java Edition.

The setup checks both mods first. When a compatible Geyser build is labeled beta or alpha, it offers that build with an early-build confirmation. Accepting applies to the bridge mod and its dependencies; other mods keep their existing release policy.

- For friends outside your home, also forward **UDP** port 19132 on your router (Bedrock uses UDP).
- Xbox, PlayStation and Switch can't add servers by themselves; GeyserMC's guide shows the workarounds.
- With the whitelist on, add a Bedrock player with the console command `fwhitelist add <name>`. Their names start with a dot (.) in game.
- Remove Geyser and Floodgate on the Mods page to turn it off.

← [Settings](Settings) · [Joining a friend's server](Joining-a-friends-server) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
