# Schedule

**Running hours:** choose **Use a schedule** and the server starts by itself when its hours begin and stops when they end; **No schedule** (the default) runs it from Start until Stop, and keeps the hours you set for later. On a computer each day is a rail: click an empty spot to add hours, drag a bar's ends in 30-minute steps, and click a bar or a day's name to open that day, with drum pickers for the times, **+ Add hours**, **Delete** and **Copy to other days**. On a phone the days are a list: tap one to open it. **Evenings & weekends**, **Copy Mon to weekdays**, **When my players are on** (from Player activity) and **Clear** fill it in quickly. **Next:** says when the hours next start or stop the server. Hours that run to midnight and on from midnight the next day are one stretch: the server isn't stopped in between. Times use this computer's clock and your 12- or 24-hour setting.

![Running hours on a weekly timeline, and the maintenance tasks](images/schedule.png)

**When hours end:** **Wait for players to leave, up to** (10 minutes to 2 hours) holds the stop while anyone is online, and **Back up first** makes a backup before it stops. Players get the in-game countdown first.

**Starting outside the hours:** Start asks how long to keep it running: **For 1 hour**, **For 2 hours** (each says when it stops), or **Until I stop it** (it runs past the end of its hours until you press Stop).

**Maintenance tasks:** **Scheduled restart** on the days you pick (M T W T F S S) at a time, with **Skip if players are online**; **Scheduled backups** every hour to every 12 hours, or every day at a time. Both show as pins on the timeline (white: restart, green: backup). **Advanced (cron)** takes any cron expression (five parts: minute, hour, day of the month, month, day of the week; `30 5 * * 1-5` is 5:30 on weekdays). A backup and a restart at the same time both happen, the backup first; one that comes while Craft Conductor is busy happens as soon as that's done. **Save schedule** saves it all; **Reset** goes back to what's saved. The same settings are `[schedule]` in `craft-conductor.toml`.

**Start Craft Conductor with Windows:** schedules only run while Craft Conductor is open. On Windows, this starts it when you sign in, without opening a browser tab.

← [Updates](Updates) · [Backups](Backups) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
