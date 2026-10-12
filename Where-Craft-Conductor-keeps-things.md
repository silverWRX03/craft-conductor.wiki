# Where Craft Conductor keeps things

- **Your servers:** the `craft-conductor` folder in your home folder (for example `C:\Users\you\craft-conductor\servers\...`), one folder per server. Each has `craft-conductor.toml` (its settings), `server/` (Minecraft, the world and mods) and `backups/`.
- **Craft Conductor's own settings:** `craft-conductor/.craft-conductor/` (sign-in, paired phones, friends' certificate, CurseForge key and Discord token; readable only by your account, on Windows too; with `backup.key`, which locks backups' passwords, keys and logs to this computer and account: deleting it can't be undone, and backups made before then restore without their locked part). Passwords and PINs are kept only as hashes. A server's `craft-conductor.toml` and `server.properties` are readable only by your account too once they hold a secret (a Discord webhook, a CurseForge key, the friends' invite secret, an RCON password), and so are server exports.
- **Shared Java:** `craft-conductor/.craft-conductor/java/`, one folder per Java version and release, used by every server on this computer (`/data/.craft-conductor/java/` in Docker). Backups and server exports leave Java out.
- **Friends' setups:** a folder of their own per launcher; their extras and joined servers are remembered in `.minecraft/craft-conductor/`.

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
