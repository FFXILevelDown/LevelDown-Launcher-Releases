# Level Down Launcher

The official launcher for **Level Down**, a fan-run FINAL FANTASY XI private server.

It installs and updates everything you need, keeps your accounts, and starts the game with Ashita or Windower in one click. It works whether you already have FFXI installed or are starting from nothing.

**[Download the latest version](https://github.com/FFXILevelDown/LevelDown-Launcher-Releases/releases/latest)** · [Website](https://leveldownffxi.com) · [Discord](https://discord.gg/qUVp9mSBEg)

---

## What you need

- Windows 10 or 11 (64-bit), or Linux / Steam Deck through Proton or Wine (see [Linux and Steam Deck](#linux-and-steam-deck))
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

## Linux and Steam Deck

The launcher runs on Linux and Steam Deck through Proton or Wine. You use the normal Windows setup file, and the launcher notices it is running under Wine and adjusts by itself. There is no separate Linux download.

### Before you start

- **Launcher 0.1.16 or newer.** Older versions get stuck on **Set up this PC** under Wine and never finish.
- **A 64-bit prefix.** The launcher won't start in a 32-bit (win32) Wine prefix. Proton prefixes are always 64-bit.
- **One prefix for everything.** Install the launcher, run it and play the game in the same prefix. The game, Ashita or Windower, and the launcher's files all live inside it.

### Steam Deck (or Steam on Linux)

Do these steps in **Desktop Mode** (Steam button, **Power**, **Switch to Desktop**). After the last step you can play from Gaming Mode.

1. Download `Level-Down-Launcher-Setup-<version>.exe` in the browser. It lands in your **Downloads** folder.
2. Open Steam. Choose **Games**, then **Add a Non-Steam Game to My Library**. Click **Browse**, set the file type to **All Files**, pick the setup file and click **Add Selected Programs**.
3. In your library, right-click the new entry and choose **Properties**, then **Compatibility**. Tick **Force the use of a specific Steam Play compatibility tool** and pick **Proton Experimental** or a recent **GE-Proton** (installed with ProtonUp-Qt).
4. Press **Play** on that entry. The installer opens: keep the suggested folder and finish. Untick launching the launcher at the end if it's offered.
5. Open **Properties** for the same entry again and change it to start the launcher instead of the installer:
   - **Target:** `"/home/deck/.local/share/Steam/steamapps/compatdata/<number>/pfx/drive_c/users/steamuser/AppData/Local/Programs/Level Down Launcher/Level Down Launcher.exe"`
   - **Start In:** the same folder, without the file name.
   - Rename the entry to **Level Down**.
   - `<number>` is the newest folder under `compatdata`. Keep the quotes, because the path has spaces.
6. Press **Play**. The launcher opens at its login screen. Carry on with [First start on Linux](#first-start-on-linux).

Keep using this one Steam entry. A second entry for the same launcher gets its own empty prefix, without your game or settings.

### Desktop Linux (Lutris or Wine)

**Lutris**

1. Click **+**, then **Add locally installed game**. Name it **Level Down** and set **Runner** to **Wine**.
2. On **Game options**, set **Executable** to the setup file and choose an empty folder as **Wine prefix**, such as `~/Games/leveldown`. Set **Prefix architecture** to **64-bit**.
3. Save and press **Play**. Install with the suggested folder.
4. Open **Configure** again and set **Executable** to `<prefix>/drive_c/users/<your name>/AppData/Local/Programs/Level Down Launcher/Level Down Launcher.exe`. Leave the prefix as it is.
5. Press **Play** to start the launcher.

If you already play FFXI through a 32-bit Lutris prefix, make a new 64-bit one for Level Down. You can point the launcher at your existing FFXI files from there.

**Plain Wine** (tested with Wine 11)

```sh
export WINEPREFIX=~/Games/leveldown
wine ~/Downloads/Level-Down-Launcher-Setup-*.exe
```

After that, start it with the same `WINEPREFIX` and `wine "$WINEPREFIX/drive_c/users/$USER/AppData/Local/Programs/Level Down Launcher/Level Down Launcher.exe"`.

### First start on Linux

From here it works as on Windows (steps 3 to 7 above), with these differences.

1. **Game folders.** Pick **Download it for me** for a clean install inside the prefix. For FFXI files you already have on Linux, choose **Use my FFXI install** and browse to them: drive **Z:** is your Linux file system, for example `Z:\home\deck\Games\PlayOnline\SquareEnix\FINAL FANTASY XI`.
2. **Ashita v4 is the easier choice.** Click **Install Ashita for me**. Windower needs .NET Framework 4.8, which the launcher can't install under Wine. To use Windower, first install it into the prefix with `winetricks dotnet48` (Steam Deck: `protontricks <number> dotnet48`).
3. **Set up this PC** installs the Visual C++ runtime and DirectX into the prefix, and writes the game settings. No permission prompts appear under Wine, so it just runs.
4. Press **Install**, then **Play**.

### What's different from Windows

| On Windows | Under Wine or Proton |
|---|---|
| Picking a character in the launcher logs you straight into it. | You choose your character on the in-game character screen each time. |
| Windows asks for permission (Yes) before setup and before Windower starts. | No prompts. Everything starts directly. |
| Microsoft downloads are checked for a valid Microsoft signature. | Wine can't check signatures, so a download is only run if it came over HTTPS from Microsoft's own servers. |
| .NET Framework 4.8 is already part of Windows. | Install it yourself with winetricks or protontricks, or play with Ashita. |

### Linux problems

| Problem | Try this |
|---|---|
| **Set up this PC** keeps saying the Visual C++ runtime is missing | Your launcher is older than 0.1.16. Check Settings, **About**, and update, or install the latest from the releases page. |
| The installer closes right away without installing | Same cause: use the 0.1.16 or newer setup file. |
| The launcher doesn't open at all | The prefix is 32-bit. Make a new 64-bit prefix (Lutris), or use Proton. |
| The launcher can't find the game, Ashita or your settings | It's running in a different prefix. Start it from the same Steam entry or Lutris game you installed it with. |
| Windower won't start | Install .NET Framework 4.8 into the prefix (`winetricks dotnet48` or `protontricks <number> dotnet48`), or switch **Play with** to Ashita. |
| The game window stays black on Steam Deck | In the entry's **Properties**, set **Launch Options** to `PROTON_USE_WINED3D=1 %command%` and try again. |

When asking for help on Discord, say whether you use Steam Deck, Lutris or plain Wine, and which Proton or Wine version.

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
