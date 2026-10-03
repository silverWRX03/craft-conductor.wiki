# What it can and can't do

**It can:**

- create a Fabric, NeoForge, Forge, Quilt, Paper, Purpur or plain (vanilla) Minecraft server, with the right Java, mod loader and mods;
- keep it on the newest Minecraft **once every mod supports it**, making a backup before each update and rolling back by itself if the new version doesn't start;
- find mods and the mods they need, test a set of mods before you commit to it, and find which mod breaks a server;
- set up your friends' Minecraft (Minecraft Launcher, Prism Launcher, Modrinth App or CurseForge) with one invite;
- let you manage it from your phone or another computer, or run it on a Linux computer without a screen, or in Docker.

**It can't:**

- make your computer reachable from the internet on every network: friends outside your home need **port forwarding** on your router. Craft Conductor can ask the router to do it (UPnP) when the router allows it; otherwise the Help page shows how;
- make mods work together when their authors haven't; it can only tell you and wait for updates;
- download CurseForge mods whose authors block downloads by other apps (you download those yourself; Craft Conductor gives you the link);
- run your server while your computer is off; it isn't a hosting service. Bedrock players can join supported Java servers through Geyser (see Friends).

[Getting started](Getting-started) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
