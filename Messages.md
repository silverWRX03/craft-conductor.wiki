# Messages

Everyday messages ("Saved", or what went wrong) appear at the **top of the screen** for a few seconds; click one to dismiss it. When Craft Conductor needs an answer (use Aikar's flags? install an craft-conductor update? a mod test finished), it asks in the **middle of the screen** with the page blurred behind, and waits until you choose. A long mod test shows its progress at the top while you keep working.

![A question waits in the middle of the screen](images/question.png)

Questions you'll meet again and again ("Stop the server?", "Quit Craft Conductor?", "Update to Minecraft …?", mods with only beta builds, Aikar's flags) have a **Don't ask me again** box, and notices you've read (online-mode is off, a mod test takes a while, closing the tab doesn't stop Craft Conductor) have **Don't show again** or **Got it**. Craft Conductor remembers that in this browser; **Craft Conductor settings → Sounds & notifications → Warnings → Show all warnings again** brings them all back. Questions about deleting or replacing things always ask.

**Warnings about this computer** show in a strip at the top of every page while they last: little disk space left on the drive with a server or its backups (under 10 GB, and in red under 3 GB), the CPU busy (90% or more) for five minutes, the computer almost out of memory, or the running servers given more memory than the computer has. Each says what to do. Craft Conductor looks every minute; each warning is also written to the log and sent to phones with notifications on, once when it starts (and again only after it has gone away, at most every six hours). **Hide** hides it on this page until it changes.

← [Creating a server](Creating-a-server) · [Your servers](Your-servers) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
