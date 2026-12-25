# Playing with friends

Send your friends an invite link. Their Craft Conductor sets up their Minecraft with the right version and mods, and adds your server to it.

![Friends outside your home: playit.gg, step by step](images/friends-outside.png)

![Invite links on the Friends page](images/friends.png)

![Posting Java and Bedrock invites to Discord](images/discord-invite.png)

#### Invite friends

On the server's **Friends** page:

1. Copy a link and send it (by Discord, text or email). The **Local link** is for friends on your Wi-Fi, the **Internet link** for everyone else. **Post to Discord** posts it for you.
2. Your friend clicks it, presses **Download** and opens the file. Craft Conductor sets up their game (see **For friends: joining a server**). Next time, the link opens their Craft Conductor straight away.

For friends outside your home, first choose how they get in, at the top of the page (see **Friends outside your home** below).

> For power users, **Advanced: invite codes and security** shows the raw invite codes (for `craft-conductor join <code>`).

#### How long links work

- A link isn't single-use: anyone who has it can use it, so you can post it in a Discord channel.
- It stops working by itself after the time under **Links work for**: 1 day, 3 days (a weekend) or 7 days at most. The page shows when.
- **Stop these links** stops them at once. **New links** makes new ones, and the old ones stop.
- Once a link stops, nobody new can set up with it. Friends who set up already keep playing, but need a new link to update their game.
- Links made with Craft Conductor 0.28 or earlier stopped when it was updated: make new ones.

> Want only people you know to play? Keep the whitelist on. A link lets friends set up and **ask to be let in**, and you decide.

#### What friends get

- The Minecraft version, the server type and every mod that runs on players' computers (mods only the server runs are left out).
- The mods tagged **Players** on the Mods page, and the memory you choose for their Minecraft.
- For a server made from a modpack: the pack's own files too (configs, scripts, resource packs). A friend's own `options.txt` is kept.
- A link to each mod they have to download themselves: a CurseForge mod whose author wants that, or a modpack's mod from GitHub or GitLab. **What friends get** names them.
- Mods that the server's mods need on players' computers are added by themselves (a message says which and why).
- One copy of each mod. When the server has a mod from CurseForge, friends get that one, also when another mod or a shader they add asks for it on Modrinth.
- Not a new mod whose update was undone because the server didn't start with it: **What friends get** names it. Friends get it once the server runs it. A mod they had already stays.

**What friends get** counts them ("9 mods: 7 Both, 2 Players"). **Edit on Mods page** opens the one mod list, where you add and remove mods and choose where each goes:

- A **Players** mod that also runs on servers can be set to **Both** or **Server**: it's added to the server too, with the mods it needs. With **Both**, friends keep it meanwhile.
- A **Server** mod stays out of friends' download, unless a mod they get needs it.
- A Modrinth mod you add to the server that runs on both sides goes to friends too. When you **Remove** it, Craft Conductor asks whether to remove it from friends' download too (**Cancel** keeps it for them).

#### Will their Minecraft start?

Craft Conductor looks inside every mod friends get, the way Fabric, Forge and NeoForge do, and checks that each one has the mods (and versions) it needs. It checks again whenever their mods change.

- If a mod the server runs is missing, friends get it anyway.
- Anything else pauses the invite: the page says **Invite links paused**, and the links and **Post to Discord** are hidden.
- **Fix on the Mods page** takes you to **Manage Mods**. The mod's row is red, with a version that works when there is one ("Use Iris 1.10.9") and **Change version**.
- Friends who open a link meanwhile are told you're fixing the mods. Once it's fixed, the same links work again.

#### Is it safe?

- The link opens Craft Conductor's invite page on GitHub. The invite itself is after the `#`, which browsers never send anywhere.
- Friends' Craft Conductor connects only to your computer, only over HTTPS: the invite carries your Craft Conductor's fingerprint, and anything else is refused.
- The Craft Conductor program always comes from GitHub, never from your server.
- The friends' port never opens the control panel.

### Friends outside your home

At the top of the **Friends** page, choose how friends who aren't on your Wi-Fi get in. (The same choice is in **New server**, and for every server in **Craft Conductor settings → Connections → Sharing with friends**.)

- **playit.gg** (the default): nothing is opened on your router. Friends join through an address playit.gg gives you. Free for Minecraft Java and Bedrock.
- **Open a port on my router:** friends join with your home's internet address, through a port your router forwards.
- **Only friends at home:** only people on this computer's Wi-Fi or network can join.

**The internet link needs one more port.** Friends' Craft Conductor downloads the setup from this computer, on the friends' download port (TCP 8766 unless you changed it). So press **Use my public IP**, and forward that port on your router, by hand or with UPnP (see **Open a port on my router** below). The port only answers while a link works.

#### The whitelist

The whitelist is on whenever the internet can reach the server: with playit.gg or an open port, with UPnP on, with a public address, or once **Check my setup** reached it from the internet.

- A new server made that way starts with the whitelist on. Type **Your Minecraft name** in New server and you're on it, so you can join (or add yourself on the **Players** page).
- A server that becomes reachable later gets its whitelist turned on by itself, and the bell says so. (Servers made with Craft Conductor 0.28 or earlier are left as they are.)
- You can still turn it off, but Craft Conductor asks every time: bots look for Minecraft servers all day, and strangers can grief your world. **Turn it off anyway** turns it off; **Keep it on** leaves it on. **New server** asks the same, each time you press **Create my server**. Once you've said yes, Craft Conductor doesn't turn it on again by itself.

#### playit.gg

[playit.gg](https://playit.gg) is another company's service in the middle: everything players send goes through it.

- **You need a playit.gg account** (13 or older, by its terms), and its program runs on this computer.
- **If playit.gg has problems**, or its program isn't running, friends can't join through it. Friends on your network still can.
- **It can add lag:** free tunnels aren't always routed through the nearest place.
- **The free plan** covers Minecraft Java and Bedrock. playit.gg doesn't publish its exact limits, and its plans can change.
- **IP bans don't work through it:** everyone seems to come from this computer. Name bans and the whitelist do work. Craft Conductor refuses **Ban IP** for those players, because it would shut everyone out, you too.

The Friends page walks you through it:

1. **Get playit.gg's program.** On Windows, press **Download and install playit.gg** (on the server's own computer). Craft Conductor downloads the installer from playit.gg's GitHub, checks it, and only then opens it. It keeps running by itself, also when Craft Conductor is closed (uninstall it in Windows' **Apps** list). On Linux, the page shows playit.gg's own commands to copy; on a Mac, a link to playit.gg/download.
2. **Connect it to your playit.gg account.** The program shows a link: open it and sign in, or make a free account. Craft Conductor never sees your playit.gg account.
3. **Add a tunnel** on playit.gg: **Minecraft Java** to this computer's port (the page says which), and **Minecraft Bedrock** to the Bedrock port if Geyser is on. **Never** point a tunnel at the control panel's port (8765 unless changed): anyone on the internet could then reach your control panel.
4. **Paste the address** playit.gg gives you and press **Save**.

Then the Dashboard shows **playit.gg tunnel**: whether it's working, answers with another server (point the tunnel at this server's port), or can't be reached. It also says if playit.gg's program isn't running. Craft Conductor checks every 5 minutes and tells you when the tunnel stops or starts working.

#### Open a port on my router

Before you choose it, know what it means: anyone on the internet can reach the server, not just your friends, and anyone who joins can see your home's internet address. Keep the whitelist on, and close the port when you don't need it.

**Craft Conductor picks the port:** a random free one between 30000 and 39999, not Minecraft's usual 25565 (the one bots try first). With Geyser on, it picks a Bedrock port too. The server has to be stopped for that. The page then says exactly which ports to forward to this computer.

- **With UPnP:** switch on **Craft Conductor settings → Connections → Sharing with friends → Router → Automatic port forwarding (UPnP)**. It asks you first, with the same warning. Craft Conductor then asks your router to forward each server's port (only servers set to **Open a port on my router**), and the friends' download port while a link works. It never forwards the control panel's port. It takes the ports back when you switch it off or quit. It also warns when forwarding can't help (your provider shares one address between homes, or there are two routers): then choose playit.gg.
- **Windows Firewall:** **Check my setup → Let them through Windows Firewall** adds the rules for these ports. Deleting the server offers to remove them.
- **By hand:** many routers have UPnP switched off. **Help → Router setup** has pictures; every router is different, so check its manual if you get stuck.

### Bedrock players (phones, tablets, consoles)

Friends playing Minecraft on a phone, a tablet, Windows (the Microsoft Store version) or a console can join a Fabric, Quilt, NeoForge, Paper or Purpur server through [Geyser](https://geysermc.org). They don't need Java Edition or Craft Conductor.

1. On the **Friends** page, press **Let Bedrock players join**. Craft Conductor adds the Geyser and Floodgate mods and offers to install them (the server restarts after the countdown).
2. Restart the server once more when the bell asks (Craft Conductor then sets Geyser to take both of Bedrock's ways to connect).
3. **Post to Discord** now offers a **Bedrock internet link** and a **Bedrock local link**. They open a page with the server's address and port, and how to add it in Bedrock. On Windows, its **Add to Minecraft** button does it. These links don't expire.
4. Players add the server with your address and the Bedrock port (19132 unless Geyser's config says otherwise), and sign in with their own Microsoft account.

- **Outside your home:** forward the Bedrock ports too (the Friends page lists them; UPnP does it for you), or add a **Minecraft Bedrock** tunnel on playit.gg. Java tunnels aren't used for Bedrock.
- **With the whitelist on:** on the **Players** page, in **Add or manage a player**, type a dot (.) and their **Xbox gamertag** (not a Java name), then press **Whitelist**. That's their name in the game too.
- Xbox, PlayStation and Switch can't add servers by themselves: GeyserMC's guide shows the workarounds.
- If a working Geyser build is only a beta or alpha, Craft Conductor asks before using it.
- To turn it off, remove Geyser and Floodgate on the Mods page.

← [Settings](Settings) · [Joining a friend's server](Joining-a-friends-server) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
