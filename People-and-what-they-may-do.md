# People and what they may do

You can invite people who help run your servers: a friend who moderates, someone who restarts the server when you're away. Each person signs in with **their own username and password**, from their own phone or computer, and only sees the servers you give them, with what you choose they may do on each. You stay the **owner**: only you sign in with Craft Conductor's own password, and only you can invite people, change what they may do, update Craft Conductor, change remote access, the router and the firewall, or make and import servers.

![People: what each person may do on each server](images/people.png)

![Editing what someone may do: a role for each server, and Customize permissions](images/person-edit.png)

A friends' invite link (the one on a server's Friends page, for joining and downloading mods) is something else: it never lets anyone into the control panel.

**Invite someone:** **Craft Conductor settings → Sign-in & security → People…** (also **People…** in Remote access & phones). It needs your own strong password and access from other devices on (see Remote access and phones), since they sign in from their own devices.

1. Press **Invite someone**, and type their name (it's shown to you, and in each server's activity next to what they do).
2. Tick each **server** they may use, and pick a **role** for it. A new person starts as a **Viewer**. Under the role, a line says what it allows.
3. For something in between, open **Customize permissions** and tick what they may do, grouped like the pages (Status, Players, Power, Backups, Updates, Console, Settings, Mods, Launch, Files, Danger). The role then says **Custom**.
4. Pick **the address in the link** (one they can reach), and press **Make the invite link**. Send them the link (or let them scan the QR code) privately, not in a group chat.

The link works **once, for 24 hours**: whoever opens it first chooses the sign-in. It opens a page that says **Welcome**, where they choose a username and a strong password and press **Create my sign-in**. Opening the link only looks: it isn't used up until they press the button. Next time, on the sign-in page, they press **Invited? Sign in with your username**, and the page remembers that on their device.

| Role | What it may do |
| --- | --- |
| **Viewer** | See the server's status, who's online, its activity and performance. |
| **Moderator** | Viewer, and manage players: kick, ban and unban, the whitelist and join requests, and a message to everyone online. |
| **Operator** | Viewer, and start, stop and restart the server, make and check backups, and check for updates. |
| **Manager** | Moderator and Operator, and read the console (with IP addresses and this computer's folders hidden), see the mods and check them, and change everyday settings (game rules, the world border, `server.properties`, when updates and backups happen). |

Moderator and Operator are separate: a moderator can't restart the server, and an operator can't kick anyone, unless you give them both (Manager, or Custom).

**Risky permissions are never part of a role.** They're marked **risky** under Customize permissions, and each one says why when ticked; saving asks once more. Give them only to someone you'd trust with this computer:

- **Type console commands**: a console command can do anything an operator can, and some mods add commands that reach files on this computer.
- **Make players operators (OP)**, and change what operators and command blocks can do.
- **Add, remove and upload mods and plugins; change what friends download**: mods are programs that run on this computer (and in friends' games).
- **Change Java, memory and launch settings, and the Minecraft version.**
- **Apply updates**, test them first and change how updates happen.
- **Open** and **Edit the configuration files**.
- **Restore backups and replace the world**; **Change how many backups are kept** (keeping fewer deletes the oldest).
- **Export the server and download the export**: the whole server, worlds and players' data included.
- **See and share the friends' invite link.**
- **Delete the server.**

Some always stay yours, whatever you tick: the setup check (**Check my setup**) and its report, **Open folder** buttons, a server's ports, the Discord webhook, where backups are copied and what they keep of passwords and keys, and the address friends are given.

**The list** shows each person with their username (or **invite not used yet** and when the link stops working), what they may do on each server, a warning when they have risky permissions, and their paired phones:

- **Edit**: their name, their servers and what they may do. It counts at once, even for pages they have open.
- **New sign-in link**: when they forgot their password, or the first link expired. Their password, fingerprint sign-ins and paired phones stop working at once, until they use the new link (their username stays).
- **Cancel the link**: an invite not used yet stops working.
- **Remove**: they're signed out everywhere at once, their phones and fingerprint sign-ins too.

**Their phones:** in **Remote access & phones**, pick the person and **Show a pairing QR code** (see Remote access and phones). A phone paired for someone can do exactly what they can, never more, and changes to what they may do apply to it at once. Phones paired before people could be invited (the old "helper" and "viewer" phones, which could act on every server) no longer sign in: invite their owner and pair them again.

**What they see:** the menu has only the pages they can use, and the server list only their servers, without folders. Buttons they can't use are left out; Craft Conductor's server checks every request anyway, so a link or an old page can't do more. A server they weren't given looks the same as one that doesn't exist. Their **Craft Conductor settings** has **Your account** (change their password, add fingerprint or face sign-in, see their paired phones), the appearance and sound settings, and phone notifications, which only tell them about their servers.

**If you forget your own password,** **Reset it to PASSWORD** on the server's own computer (or `craft-conductor web-password --reset`) signs everyone out (on the sign-in page it asks for a code it writes to a file in Craft Conductor's folder, `craft-conductor-reset-code.txt`: open the file and type the code, which works once, for 10 minutes), phones too, and links and pairing codes not used yet stop working. The people you invited keep their accounts and sign in again with their own passwords. Changing your own password signs out only your own sessions.

← [Remote access and phones](Remote-access-and-phones) · [Craft Conductor settings](Craft-Conductor-settings) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
