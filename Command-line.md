# Command line

Everything also works in a terminal:

```
craft-conductor start              # the control panel with your servers (what double-clicking does)
craft-conductor join <invite>      # set up this computer's Minecraft for a friend's server
craft-conductor status             # what's installed
craft-conductor check / update     # see and apply updates
craft-conductor backup / restore   # back up or restore a server
craft-conductor player ...         # kick, ban/pardon, op/deop and whitelist
craft-conductor web-password       # show or change the sign-in (--set, --pin, --reset)
craft-conductor service install --panel   # Linux: run craft-conductor at boot (this machine only;
                                          #   add --network to open the panel to your home network)
craft-conductor self-update        # update craft-conductor itself (--channel beta for early versions)
craft-conductor uninstall          # remove Craft Conductor from this computer: shows what happens; --yes does it
```

`craft-conductor run`, in a server's folder, runs only that server. With its control panel switched off and no running hours set, it ends when the server is stopped with `stop` in its console or `/stop` in the game: nothing would be left that could start it again.

Run `craft-conductor --help` (or `craft-conductor <command> --help`) for everything.

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
