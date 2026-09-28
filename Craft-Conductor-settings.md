# Craft Conductor settings

- **Sign-in:** change your password or PIN. There's always one.
- **Remote access & phones:** see above.
- **Sharing with friends:** the friends' port and your public address, a playit.gg tunnel, and **Router**: open the ports on your router by itself (UPnP).
- **CurseForge:** searching CurseForge needs an API key (free, from console.curseforge.com); release builds of Craft Conductor can include one.
- **Discord:** add a bot to post invites to a channel. **Live status message:** pick a Discord server and channel, and **Keep a status message there**: one message that always shows whether each server is online, how many are playing and its Minecraft version (and your public address, if set). Craft Conductor edits it as things change and says when Craft Conductor is closed; **Stop** ends it. The bot never reads the channel.
  - **Whitelist through Discord:** friends type `/whitelist` and their Minecraft name in your Discord server (with several Minecraft servers, they pick one too). Only they see the answer. Pick what happens: **Ask me first** puts them on the Players page to **Allow** or **Ignore** (and tells you, like any request to join), or **Let them in straight away** adds them to the whitelist at once, optionally **only members with a role** you pick (others are asked for instead). **Turn on** starts it; the card shows whether Craft Conductor is listening. It works while Craft Conductor is open. If `/whitelist` doesn't show up in Discord, add the bot again with **Add it to another Discord server** (bots added before Craft Conductor 0.18 lack the permission for commands) and restart Discord. The bot still never reads messages: Discord only sends it the command.
- **Notifications:** **Notify me in this browser** shows a notification when a server stops unexpectedly, an update is ready, someone joins (off by default) or something Craft Conductor was doing fails, while Craft Conductor's tab is in the background. The browser asks first. It works when the address is localhost (or HTTPS).
- **Display:** kept in this browser.
  - **Size:** how big text and buttons are: **Automatic** (bigger on big screens), Smaller, Normal, Larger or Largest.
  - **Contrast:** **High contrast** gives black or white backgrounds, stronger text, borders on every button, underlined links and a thick outline around what the keyboard is on. **Automatic** turns it on when your computer asks for more contrast.
  - **Motion:** **Less motion** stops the animations (sliding panes, the spinning and drifting). **Automatic** follows your computer's "reduce motion" setting.
- **Language:** Craft Conductor's pages in English, Español, Português, Français, Deutsch, हिन्दी, 中文, Tiếng Việt, العربية (right to left) or 한국어. **Automatic** follows your browser's language. The choice is kept in this browser; the buttons, menus and short messages are translated by machine (so they may have mistakes), and this manual stays in English.
- **Warnings:** how many warnings you've hidden with "Don't ask me again", and **Show all warnings again**.
- **About Craft Conductor:** the version, **Check for Craft Conductor updates**, the Craft Conductor folder, the notice and open-source licenses. Craft Conductor also checks by itself: when a new version is out, a message offers to install it (it stops your servers cleanly and restarts).
- The sun/moon button in the top corner switches between day and night.

![Craft Conductor settings](images/craft-conductor-settings.png)

![Display: size, contrast and motion](images/display.png)

### Keyboard and screen readers

Everything in Craft Conductor works with the keyboard and a screen reader (NVDA, JAWS, VoiceOver, TalkBack, Narrator).

- **Tab** and **Shift+Tab** move between buttons, links and fields; **Enter** or **Space** presses a button. A clear outline shows where you are.
- The first **Tab** on a page reaches **Skip to main content**, which jumps past the menu. After you pick a page in the menu, the keyboard starts at the top of that page, and the browser tab's title names the page and the server.
- A window that opens (a question, Check my setup, a mod's config files…) keeps **Tab** inside it until it closes. **Escape** closes it (the same as its Close or Cancel button), and the keyboard goes back to where you were.
- In the config file editor, **Tab** indents. To leave the editor, press **Escape**, then **Tab**. **Ctrl+S** saves.
- On the map preview, the arrow keys move the map, and **+** and **-** zoom.
- Messages (Saved, errors, a server starting or stopping) are read out by screen readers as they appear.

← [Remote access and phones](Remote-access-and-phones) · [Troubleshooting](Troubleshooting) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/mcsm/webui/manual.md): change it there, not here._
