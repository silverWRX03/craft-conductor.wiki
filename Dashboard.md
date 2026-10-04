# Dashboard

**Start**, **Restart** and **Stop** are at the top of every server page. The Dashboard shows four resource cards: **CPU**, **RAM**, **Disk** (space used and free on the server's filesystem), and **Players**. On a phone these form a 2×2 grid. The boxed **Live console** sits alongside **Connected Players** and **Runtime Parameters** on a wide screen, with those details below it on a phone. Performance, updates and activity remain underneath. Stopping warns players and saves the world first.

![The Dashboard of a running server](images/dashboard.png)

![A server that didn't start: what went wrong, and the fix](images/dashboard-problem.png)

**When something goes wrong** (the server crashed, or didn't start), the Dashboard says what happened in plain words, shows what Minecraft said, and offers the fixes Craft Conductor can do: **Remove** or **Switch off** the mod to blame, **Add** a mod that another one needs, **Give it more memory** when it ran out, **Let Craft Conductor pick the Java version**, **Use a free port**, **Accept the EULA**, or **Open Backups** when the world looks damaged. After a fix, **Start the server**; **Dismiss** hides the message.

### Performance

While the server runs, **Performance** on the Dashboard shows how well it keeps up: **TPS** (ticks per second; 20 is smooth, under about 17 players feel lag) and, where the server reports it, **ms per tick** (under 50 keeps up), with a small graph of the last hour. Craft Conductor asks the server now and then while the Dashboard is open (Minecraft 1.20.3 and newer, Paper, Purpur, Forge and NeoForge can tell). When it's behind, **What slows a server down** lists the usual causes. With the **spark** mod installed, **Profile 30 s with spark** makes a detailed report of what the server spends its time on, and a link to it appears there.

![Performance, with the last hour's graph](images/performance.png)

**Find what's causing lag** (while the server runs) watches the server for 30 seconds with Minecraft's own profiler, then looks through the saved world. The report says, in plain words, where each tick's time goes (mobs and other entities, machines like hoppers and furnaces, loading and making land, ...), which kinds cost most (cows, hoppers, a mod's machine; mods are named), and the busiest places by their coordinates ("around x 1208, z -392 in the Overworld: 410 in all (380 cow, ...)"), each with what to do about it. Craft Conductor also does this by itself when the server keeps falling behind while people play (at most once an hour), and tells you (on Discord too, if set up); switch that off under Settings → Updates.

### Check my setup

**🩺 Check my setup** (in the Server box on the Dashboard) checks what most often stops a server or keeps friends out, and says what to do about each: the server is installed and the EULA accepted, Java is there, the server's memory fits this computer, there's disk space, the port is free (or another program has it), accounts (online-mode), the friends' download port and public address, the router's port forwarding, Windows Firewall, and whether Craft Conductor has an update.

![Check my setup](images/check-my-setup.png)

- **Fix buttons:** where Craft Conductor can put something right itself, the check has a button: **Read and accept the EULA**, **Download Java now**, **Use N GB** (memory that fits this computer), **Delete old backups** (keeps the newest 3) when the disk is nearly full, **Use a free port** when another program has the server's, **Turn it on** for account checks, **Use my public IP** for friends' downloads, **Ask my router (UPnP)** to forward the port, and **Let them through Windows Firewall**. Changes to memory, the port and accounts apply at the server's next start. The checks run again afterwards.
- **Windows Firewall:** it reads the firewall's rules (no administrator rights needed) and says whether the server's port and the friends' download port get through on the network you're on. Windows calls many home networks "public", and its own "allow Java?" prompt only ticks private networks, so friends on your Wi-Fi can be blocked even after Allow; answering Cancel there blocks Java altogether. **Let them through Windows Firewall** asks for permission once (Windows' administrator prompt, on this computer only), then adds rules named "Craft Conductor: …" for those ports on private and public networks, and removes Windows' block rules for Craft Conductor's own Java. You can see or delete the rules under Windows Security → Firewall → Advanced settings → Inbound Rules.
- **Test from the internet** (with the server running) asks ifconfig.co, an outside service, to connect to your public address on the server's port: the surest way to know friends outside your home can join. It runs only when you press it.
- **Report for a bug report** downloads a zip with the checks, versions, the server's settings and the ends of the logs, with passwords, keys, webhooks, invite secrets and players' IP addresses taken out. Look through it, then attach it to a [bug report](https://github.com/silverWRX03/craft-conductor/issues/new/choose).

### Playing on the same computer

**Play on this computer** (on the Dashboard, in a browser on the server's own computer) sets up this computer's Minecraft for the server, the same way friends' Craft Conductor does: the right version, mod loader and mods, added to the launchers you pick, joining at `localhost`. Press it again after the server updates.

Before it starts, Craft Conductor says what running both on one computer means, with this computer's numbers:

- **Resource heavy:** the game and the server both take a lot of memory (RAM) and CPU. Craft Conductor adds up the server's memory, Minecraft's and about 3 GB for everything else; if that's more than the computer has, it says so, and both would lag or crash. Give the server less memory (Settings), choose less for Minecraft, or play on another computer.
- **Lag spikes:** when players join or the server loads new terrain while you're in an intense moment, the game can drop frames and the server can lag (TPS).
- **Heavy modpacks:** a heavy modpack (100+ mods) or a large public server (15+ players) strains a personal computer heavily and isn't recommended; Craft Conductor says how many mods the server has and how many players it allows, and flags 100+ mods.

The general warning has **Don't ask me again**; a memory shortage or a heavy server is always pointed out.

← [Your servers](Your-servers) · [Console](Console) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
