# Remote access and phones

By default only the server's own computer can open the control panel: it listens on `127.0.0.1` (this computer only), even on a computer without a screen, until you turn on access from other devices. **Craft Conductor settings → Connections → Remote access & phones** (also a button on the New server page) lets other devices in:

![Remote access & phones](images/remote-access.png)

![On a phone](images/phone.png)

- It needs a **strong password**: 12+ characters with an uppercase letter, a lowercase letter and a special character. PINs don't work from other devices.
- During **New server** setup, turn on **Allow access to this control panel from other devices** and keep working. After the server is created successfully, Craft Conductor applies remote access and opens phone setup, followed by **Continue to Friends** if you chose a friends' download. Only the control-panel listener restarts: your work, sign-in and Minecraft servers stay open. Outside setup, use **Apply remote access** to apply a saved change. If it cannot apply, the previous connection is restored so you can retry.
- **Pair a phone** for one of the people you invited (see People and what they may do): pick the person, then scan the QR code with the phone's camera and open the link. The code works once, for five minutes; **Cancel this code** stops it sooner (so does turning off access from other devices, or removing every phone). The phone signs in by itself afterwards, with its own key. At the **Tailscale, secure** address, the phone then offers to install the app (see The phone app); at other addresses Craft Conductor opens in the phone's browser, and the dialog says so. No secure address yet? **Set up the secure Tailscale address** is right there.
- **Pair with a code:** the code is also shown under the QR code (like `ABCD-EFGH-JKLM`). On the phone's sign-in page, choose **Pair with a code** and type it. That's how an iPhone's Home Screen app is paired: it doesn't share Safari's sign-in.
- A paired phone does exactly what its person may do, on their servers, never more. What it does shows in the activity with the person's and the phone's names. Phones paired before people could be invited (the old helper and viewer phones) no longer sign in: pair them again for a person.
- **People, and their phones:** **People…** opens the list of people you invited (see People and what they may do).
- Each paired phone is listed with its person and when it was last used, and can be signed out on its own; removing a person, or making them a new sign-in link, signs out their phones.
- Away from home, use **Tailscale** (free) rather than opening the control panel's port on your router. For HTTPS, give Craft Conductor a certificate (for example from `tailscale cert`).

### The phone app

Craft Conductor can live on your phone's home screen like an app, and send **notifications** even when it's closed: when a server crashes or won't start, a friend asks to join, an update is held back, the lag finder finds something, and everything else Craft Conductor would post to Discord. It's set up under **Craft Conductor settings → Connections → Phone app**:

1. **A secure address.** Phones only install web apps and deliver their notifications for a page with a real certificate. The easy way is **Tailscale** (free for personal use): install it on this computer and your phone, signed in to the same account, then press **Check for Tailscale** and **Use Tailscale for the phone app**. The control panel gets an address like `https://your-computer.your-tailnet.ts.net` that only your own devices can reach; it isn't on the internet. (The first time, Tailscale may ask you to switch HTTPS on for your account: follow the link, then press the button again.) It needs a strong password first, because the phone signs in as another device. A Cloudflare Tunnel or your own domain with a real certificate works too (add its name to `[web] allowed_hosts`).
2. **Put it on your phone.** Pair the phone under **Remote access & phones** with the **Tailscale, secure** address (Tailscale on on the phone), or open the secure address on the phone and sign in. After scanning the pairing QR code:
   - **Android:** the phone is paired, then **Install the app** puts Craft Conductor on the home screen (or, in Chrome's menu, **⋮ → Install app** or **Add to Home screen**). If there's no such option, the QR code opened inside the camera app: open the page in Chrome first.
   - **iPhone or iPad:** the page says **Get the app first**: press **Share → Add to Home Screen**, open Craft Conductor from the Home Screen, choose **Pair with a code** and type the code the page shows. iPhones only allow notifications for apps added this way, and the Home Screen app doesn't share Safari's sign-in, which is why it's paired there. (**Just use it in Safari** pairs Safari instead.)
3. **Turn on notifications here**, in the app, under **Craft Conductor settings → Connections → Phone app**. **Send a test** checks it works. Each device with notifications on is listed; **Remove** stops them for that device, and **Turn off** does it on the device itself. Notifications this device gets also go in its **bell** (see **Messages**), for the person signed in there.
4. **Choose what you hear about.** Under **Notify this device about**, tick what this device should get: a server crashed or wouldn't start, friends asking to join, updates, lag, backups, the playit.gg tunnel, this computer (disk space, CPU, memory), a server started (off at first) and everything else. Each device has its own choices, kept when notifications are turned off and on again.

The app follows the phone's light or dark setting (unless you pick Light or Dark with the theme slider), and the phone's status bar matches.

**On the phone, the top of the page says where you are.** Opened at a plain address (like `http://192.168.1.50:8765`, the home network address, or a pairing code made for it), Craft Conductor is a web page in the browser: phones won't install it as an app from there, and "Add to Home Screen" only makes a bookmark that opens a browser tab. The message says so, and links to the secure Tailscale address when there is one. At the secure address it offers **Install the app** (or says how: Share → Add to Home Screen on an iPhone), and once it's installed, **Turn on notifications**. **Not now** hides it for two weeks. A paired phone, which can't open Craft Conductor settings, turns its notifications on here. When pairing a phone, the **Tailscale, secure** address is picked first, and the dialog says when another address will only open in the browser.

Notifications go through your phone's own push service (Apple's, Google's, Mozilla's or Microsoft's), encrypted so that only your phone can read them. A paired phone can turn its own notifications on and off, even as a viewer. Someone you invited is only told about their own servers, never about Craft Conductor itself.

← [Joining a friend's server](Joining-a-friends-server) · [People and what they may do](People-and-what-they-may-do) →

---
_This page is the user manual that comes with Craft Conductor (Help → User manual in the app). It's made from [manual.md](https://github.com/silverWRX03/craft-conductor/blob/main/src/craft_conductor/webui/manual.md): change it there, not here._
