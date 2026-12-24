# Backups

A backup is a copy of the whole server that you can go back to. Craft Conductor makes one before every update by itself, and you can make one any time.

![Backups, each checked, with what changed since the one before](images/backups.png)

#### Make a backup

- Type a label if you like (say "before the castle"), then press **Back up now**. It works while the server runs.
- Craft Conductor keeps the newest 10 (change it under **Backups to keep**).
- To make them by itself, set **Scheduled backups** on the **Schedule** page.
- Backups go in the server's own `backups` folder. If you chose a folder for backups (**Craft Conductor settings → Folders**), they go there instead, in a folder named after the server.

#### The list

- Each backup is checked right after it's made: every file is read back. **✓ checked** means it can be restored. If something is wrong, it says what (and a message tells you). **Check** checks an older one.
- Each row says how many things changed since the backup before.
- **What was backed up?** shows what the backup holds, **what changed** (mods added, removed or updated, a new Minecraft, settings, config files, the world's size) and its check.

#### What goes in a backup

Under **Backup settings**, tick what your backups hold (the ones you make and the scheduled ones):

- **World**, **Mods and plugins**, **Mod and plugin configs**, **Player lists (ops, whitelist, bans)** and **Web map files (BlueMap, Dynmap)**.
- **Passwords, keys and IP bans** and **Logs and crash reports** (the logs show players' IP addresses). These two are *locked to this computer*.

Each backup also notes the Minecraft version, the mods, the server's settings and Craft Conductor's settings for it, so it can put the whole server back.

> Backups made before an update or a new world always hold everything needed to go back.

**The locked part:** only Craft Conductor on the computer, and the account, that made the backup can open it. Restored anywhere else, the backup brings back everything else, and the server keeps its own passwords, keys, IP bans and logs.

#### Restore a backup

Stop the server first, then press **Restore…** on a backup and choose:

- **Roll back the whole server:** it first lists exactly what it will undo, then puts everything back: the world, the mods, the configs and Craft Conductor's settings for the server. For a server made from a modpack, the pack's version goes back too. A mod file of your own goes back to where it was at the backup: with the server's mods or with your friends'. One the backup hasn't got is kept in the mods folder, switched off, and the message says which.
- **Put back an area…:** undoes damage in one place (griefing, a creeper crater) and keeps the rest of the world as it is now. Type two opposite corners (the x and z numbers F3 shows in the game) and pick the Overworld, the Nether or the End. Blocks, chests, animals and villagers there go back to how they were; players' inventories don't change. It needs a backup that holds the world. The world is backed up first, so you can undo it.

Restoring is safe:

- The backup is unpacked next to the server first. The server is only replaced once that worked.
- A damaged backup, one that's too big for the free disk space, or one with a file that would land outside the server's folder is refused. The server stays exactly as it was.
- If a backup left something out (say the logs), the server keeps its own copy of it.
- A backup that was cut short (the disk filled up, or Craft Conductor stopped while making it) is never listed, and its unfinished file is removed.
- Backups made before Craft Conductor 0.15 only hold the files: **Restore the whole server** puts those back, and an update check then puts the mod list right.

#### A second copy, somewhere safe

A backup on the same disk is lost if the disk breaks. Keep a second copy somewhere else:

- **Also copy every backup to:** a USB drive, or a folder that OneDrive, Dropbox or Google Drive syncs. Each backup is copied there too, in a folder named after the server, keeping the newest few. If the drive isn't plugged in, the backup is still made and the copy is skipped. (Two servers with the same folder name each get their own: `Survival` and `Survival-2`.)
- **Your cloud:** connect one first in **Craft Conductor settings → Folders → Cloud backups** (Google Drive, Dropbox, OneDrive or S3-style storage). Then Backup settings show **Also copy to** your cloud, and **Copies to keep there** (older ones there are deleted).

With a cloud connected:

- Each new backup is copied there in the background, one at a time, into a folder named after the server inside `Craft Conductor backups`, with its details (its settings and mod list), so one brought back restores the same way as the original.
- The **Cloud** column shows each copy: **Uploading** (with how far it got), **Waiting**, **In Google Drive** (or your cloud), **Not kept there** (its copy there was deleted to keep **Copies to keep there**), or **Not copied** with the reason and **Try again**.
- **Copy now** copies an older backup.
- The **In** your cloud card lists the server's backups there. **Cloud only** ones have **Download**: it puts the backup back in the list, so you can **Restore…** it.
- If the cloud sign-in stops working, backups are still made on this computer, the bell tells you, and the copies wait until you sign in again.

> Moving the server to another computer? Backups are for this computer. Use **Export server…** (at the bottom of this page, or **Settings → Move to another computer**): it packs the server in one file, and you pick what goes in.

← [Schedule](Schedule) · [Java](Java) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
