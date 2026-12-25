# Console

The console is the **Live console** on the server's **Dashboard** (there's no separate Console page; an old link to it opens the Dashboard, ready to type). It shows Minecraft's live output. The switch at its top right, **Activity / Console**, shows instead **Activity**: what Craft Conductor did for this server (starting and stopping it, backups, updates and problems), newest first. The command box is there either way, and this browser remembers which you chose. Someone you invited who may not read the console sees only Activity. Type a server command (without the `/`, e.g. `say hello`) and press **Send**; the up/down arrows recall earlier commands. One command at a time: a command with a line break or other control characters is refused (a line break would sneak in a second command). `stop` typed there, or an operator's `/stop` in the game, does the same as the **Stop** button: the server stays off until someone presses **Start** (or its running hours begin again), and Activity says who stopped it. Only when the server ends without being told to, that's a crash, and it starts again by itself (an operator's `/stop` counts as one too when the game rule that logs operators' commands is off: Craft Conductor can't see it then). **Logs folder** and **Crash reports**, at the top right of the Live console, open those folders (on the server's own computer).

![The Live console on the Dashboard](images/console.png)

← [Dashboard](Dashboard) · [Players](Players) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
