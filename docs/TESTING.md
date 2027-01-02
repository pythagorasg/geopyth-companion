# Help test GeoPyth Companion 1.1.0

[Ελληνικά](TESTING.el.md)

Thank you for trying a test version. It has a lot that version 1.0.3 doesn't, and some of it has **never been used in the real game** yet. That is what you can help with.

## 1. Install it

1. Open the [Releases page](https://github.com/pythagorasg/geopyth-companion/releases) and find the newest version marked **Pre-release**.
2. Under **Assets**, download `GeoPyth-Companion-Setup.exe`.
3. If GeoPyth Companion is open, close it. Then run the file. It doesn't need administrator rights.
4. Windows may say **"Windows protected your PC"**, because the app has no paid signature. Press **More info**, then **Run anyway**. Only do that for a file you got from this page.
5. Answer the questions:
   - **Earlier copies.** If the app is already on your PC, installed or unzipped somewhere, you see where. Leave the tick and they are removed. Only the app's own files go; anything else you put in that folder stays.
   - **Your history, notes, lists, builds and settings.** Choose **Keep them** to go on where you left off.
   - **Where to install.** Leave it as it is, or press **Browse**. The app always gets a folder of its own.
6. Look at the top right of the app: it shows the version you have.

## 2. Get the next version from inside the app

You only download it once. After that:

1. When there is a newer test version, a bar appears at the top of the app. You can also look yourself: **Settings → Updates → Check now**.
2. Press **Update now**. The app downloads the new version, compares it with the checksum GitHub gives, installs it and opens again.
3. Your settings, history, notes and builds stay, and it stays in the folder you chose. Nothing is installed until you press the button.

When the finished 1.1.0 comes out, the same button brings you to it.

## 3. What to try

Do as many as you like, in any order. For each one: did it do what the app said it would?

| # | Try this | It should |
|---|---|---|
| 1 | Press **F3** in the game a few times | Open the app over the game and take you back. F3 never ends a scan |
| 2 | **Settings → Keys**: change both keys, then use them in the game | Work at once, without saving |
| 3 | Rest the mouse on a button for three seconds | Explain what the button does |
| 4 | **My stuff → Read my ships from the ASOP**, press Start, open an ASOP terminal, scroll slowly to the end, press **Ctrl+F3** | Show your ships and where they are. You check the list before it is saved |
| 5 | **Goals → Crafting → Read them from the fabricator**, press Start, open the fabricator's blueprint list, scroll slowly to the end, press **Ctrl+F3** | Show your blueprints. You check the names before they are saved |
| 6 | Press F3 in the middle of a scan, then **Back to the game** | Pause the scan, then go on |
| 7 | Accept a cargo contract in the game | Appear in **Hauling & refinery** by itself |
| 8 | Turn on **Widget** at the top and fly | Stay over the game, with your clicks going through it |
| 9 | **Mining → Where is the number?**, draw a box around the scanner number, then **Scan now** | Read the number and name the ore |
| 10 | **Settings → Live from the game** (Star Citizen 5.0 and later) | Show your balance, place and ship |
| 11 | **Settings → Phone or tablet**, scan the QR code with a phone on the same Wi-Fi | Show your run, clocks and price search |
| 12 | Install it while an older copy is on the PC | Show where the old copy is, remove it, and keep your data |
| 13 | Press **✕ Clear** on a few pages | Empty what you chose, and keep what you saved |

The scans work best with the game in **Borderless** window mode.

## 4. Tell us what happened

Open a [test report](https://github.com/pythagorasg/geopyth-companion/issues/new/choose). You need a free GitHub account.

The most useful things to add:

- the version at the top right of the app
- which number from the list above, and what happened instead
- your screen resolution and the game's window mode
- for a scan that missed or misread a name: a **full-size screenshot** of that game screen

> **Before you post a picture or a log:** anyone can see it. Cover your player name, other players' names and your balance. Don't post your whole `Game.log`; it holds account details and other people's names.

## Going back to 1.0.3

Remove the test version in Windows **Settings → Apps**, then download 1.0.3 from the [latest release](https://github.com/pythagorasg/geopyth-companion/releases/latest). Before you start, you can copy the folder `%APPDATA%\GeoPyth Companion` somewhere safe.
