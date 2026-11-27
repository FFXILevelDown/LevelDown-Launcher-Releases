# Level Down Launcher

The official launcher for **Level Down**, a fan-run FINAL FANTASY XI private server.

It installs and updates everything you need, keeps your accounts, and starts the game with Ashita or Windower in one click. It works whether you already have FFXI installed or are starting from nothing.

**[Download the latest version](https://github.com/FFXILevelDown/LevelDown-Launcher-Releases/releases/latest)** · [Website](https://leveldownffxi.com) · [Discord](https://discord.gg/qUVp9mSBEg)

---

## What you need

- Windows 10 or 11 (64-bit)
- An internet connection
- Disk space: about **1 GB** if you already have FFXI, or about **16 GB** if the launcher downloads FFXI for you (a 7 GB download)
- A Level Down account (you can make one in the launcher, see step 3)

## 1. Download

1. Open the **[latest release](https://github.com/FFXILevelDown/LevelDown-Launcher-Releases/releases/latest)**.
2. Under **Assets**, download **`Level-Down-Launcher-Setup-<version>.exe`**. You don't need the `.blockmap` or `latest.yml` files; the launcher uses those to update itself.

> **"Windows protected your PC"?** Windows shows this for new programs it hasn't seen often. Click **More info**, then **Run anyway**. Only download the launcher from this page.

## 2. Install

1. Run the setup file and choose where to install the launcher (the suggested folder is fine).
2. On the **Shortcuts** page, choose whether you want a desktop shortcut and whether to pin the launcher to the taskbar.
   Windows only lets *you* pin apps, so if you tick **Pin to the taskbar**, the launcher shows you how the first time it opens: right-click its taskbar button and choose **Pin to taskbar**.
3. Finish, and the launcher opens.

## 3. Your account

- **New player:** click **Create an account**, choose an account name, and enter your email and a password. We email you a link: **click it to activate your account** (check your spam folder if it doesn't arrive). You can also sign up on the [website](https://leveldownffxi.com).
- **Log in** with your account name and password. Tick **Remember me on this PC** to stay logged in.
- If you turned on an authenticator app for your account, the launcher asks for its 6-digit code.
- Forgot your password? Use **Forgot password?** on the login screen.

The same account works for the game, the launcher, the website and LD Companion.

## 4. Tell the launcher where FFXI is

Open **Settings** → **Game folders**. The launcher looks for everything by itself on first start, so this is often already filled in.

- **Use my FFXI install**: you already have FINAL FANTASY XI. The launcher only adds the Level Down files (about 8 MB) and never changes your own game files.
- **Download it for me**: you don't have FFXI. The launcher downloads the full game into its own folder. It's a 7 GB download; if you close the launcher, it carries on where it left off.

If something wasn't found, **Find my folders again** searches your PC once more.

## 5. Ashita or Windower

Level Down is played through **Ashita v4** or **Windower 4**. You need one of them.

- Already have one? The launcher usually finds it. If not, use **Choose…** under Ashita v4 or Windower 4.
- Don't have either? Click **Install Ashita for me** or **Install Windower for me** and choose a folder.
- Under **Play with**, pick which one to use.

The launcher adds what Level Down needs (the XIPivot plugin and a small helper addon) to whichever one you use. Your own addons and settings stay as they are.

## 6. Set up this PC

If something FFXI needs is missing from Windows, the launcher shows **Set up this PC**. Click it and it installs what's needed, such as:

- Microsoft Visual C++ runtime (x86), for Ashita and many plugins
- DirectX 9.0c, for several older plugins
- .NET Framework 4.8, for Windower
- Standard game settings and the game's location, if the launcher downloaded FFXI for you

Windows may ask for permission: press **Yes**. If **Set up this PC** doesn't appear, nothing is missing.

## 7. Install and play

1. At the bottom right, press **Install** the first time, or **Update** when the launcher says there's an update.
2. Press **Play**.
   - If the launcher downloaded FFXI for you, Windows asks once for permission to register the game. Press **Yes**.
   - Windower asks for permission every time it starts. Press **Yes**.
3. **First time on a new account?** You arrive at the character screen with no characters. Create one in the game.
4. Next time, pick that character in your account's character list, and **Play** logs you straight into it. Choose **Choose in game** if you'd rather pick each time.

## Keeping up to date

- **The launcher updates itself.** When a new version is ready, a bar says so with a **Restart to update** button (closing the launcher installs it too). Settings → **About** shows your version and has **Check for updates**.
- **Game files:** when Level Down's files change, the launcher shows **Update**. Press it before playing.
- **Something broken?** Settings → **Verify / repair files** checks every file and replaces any that are missing or damaged. It reads the whole game, so on a hard drive it can take 10 minutes or more.

## More than one account

Click **Add account** to keep several accounts in the launcher. Each one can have its own character. **Play all** starts them one after another.

## Tools

On the **Tools** tab:

- **Follow the leader**: pick a leader and tick who follows. Your other characters use the game's own follow, and follow again after zoning.
- **Map**: a live map of where your characters are.
- **Timers**: World Boss and Domain Invasion times, login rewards and weekly bonuses. Turn on **Notifications** in Settings to be told when they start.

On the **Addons** tab you can switch your Ashita or Windower addons and plugins on and off.

## Problems?

| Problem | Try this |
|---|---|
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| Can't log in | Check you clicked the link in the activation email. Use **Forgot password?** if needed. |
| No activation email | Check your spam folder, then use **Resend activation email**. |
| Play does nothing, or the game closes right away | Make sure you pressed **Yes** on the Windows prompts, then try Settings → **Verify / repair files**. |
| An addon or plugin misbehaves | Switch it off on the **Addons** tab and play again. |
| Antivirus blocked something | Allow the launcher's folder, or restore the file, then **Verify / repair files**. |

Still stuck? Ask on our **[Discord](https://discord.gg/qUVp9mSBEg)**.

## Uninstall

Settings → **Uninstall Level Down Launcher…**, or Windows Settings → Apps. You can choose to delete the game files the launcher downloaded as well. Your own FFXI install is never touched, and your game account and characters stay on the server.

## Safety

- Only download the launcher from **this page**.
- The launcher only downloads game files from Level Down's own file host, and checks every file against a list signed by the Level Down team before using it. A changed or damaged file is never used.
- Launcher updates are signed by the Level Down team too. The launcher checks that signature before installing an update, and never installs one that isn't signed.
- With **Remember me on this PC** ticked, your password is saved encrypted by Windows, readable only by your Windows user. Without it, nothing is saved. **Forget all accounts on this PC** (Settings) removes them all.
- No one from Level Down will ever ask for your password.

---

Level Down is a fan-run private server. FINAL FANTASY XI is a registered trademark of Square Enix Co., Ltd. Level Down is not affiliated with or endorsed by Square Enix. Ashita and Windower are made by their own teams.
