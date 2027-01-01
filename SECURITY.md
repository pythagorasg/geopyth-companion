# Security and privacy

## What GeoPyth Companion accesses

| Accesses | Why |
|---|---|
| Its own settings and data in `%APPDATA%\GeoPyth Companion\` | To save My stuff, notes, timers and settings |
| The public UEX Corp API (`api.uexcorp.uk`) | To download prices, stock, distances, items, ships and locations |
| The Star Citizen Wiki API (`api.star-citizen.wiki`) | To download the public list of cargo names, and the specifications of an item or ship when you open it (only that item's ID or name is sent), the public list of blueprints, and items no shop sells (the words you type in Search are sent, if they are 3 letters or more), and the public lists of ores, mining equipment and ship parts. Readable names for item codes found in your log are asked for the same way, once each |
| UEX Corp's picture addresses (`assets.uexcorp.space`, `cdn.uexcorp.space`) | To show a ship's photo when you open that ship. The photo is then kept on your PC |
| Citizen Starter Guide (`citizen-starter-guide.com`) | To show the picture their page offers for links, when you open a blueprint. It is kept on your PC for 30 days |
| The official status page (`status.robertsspaceindustries.com`) | To show if the game servers are up, every 10 minutes. Can be turned off in Settings |
| GitHub (`api.github.com`) | To ask if there is a newer version. Can be turned off in Settings. Only when you press **Update now** does the app download the installer from this repository's release, compare it with the checksum GitHub gives, and run it |
| **From version 1.1.0:** the game's official telemetry on this computer (`127.0.0.1:2942`) | Only if you turn it on. It reads your balance, place, ship and tracked contract to show them on this computer. It only listens and never triggers a game action. The numbers aren't stored or sent anywhere, not even to the phone page. The passphrase is kept encrypted by Windows until you press **Forget it** |
| Screenshots of the game | Only after you press Start to read your blueprints from the fabricator or your ships from the ASOP, only while the game is in front, and until you stop it. They are read on this computer and thrown away |
| A screenshot of the area you choose | Only if you use the screen scanner. It is read on this computer and thrown away |
| Your home network (port 47631) | Only if you turn on the phone page. It answers devices on your home network that have the link |
| Windows sign-in start-up list | Only if you turn on "Start with Windows" |
| Star Citizen's `Game.log` and `logbackups` (read only) | To build your history |
| The RSI Launcher's settings and logs (read only), and the running game's file location | To find where the game is installed |
| The position and focus of the Star Citizen window | To show the overlay on top of the game |
| Whether your chosen hotkey is held down, while the game is in front | To open the overlay when the game keeps Windows from passing on hotkeys. No other keys are looked at |

It does **not** read or write the game's memory, inject code, change game files, collect analytics, or send your data anywhere. Your own handle and account IDs are not saved in the history. Names of other players can be saved if the log says they killed you or you killed them.

## Reporting a vulnerability

If you find a security problem, please **don't** open a public issue. Use GitHub's private vulnerability reporting instead: go to the **Security** tab of this repository and choose **Report a vulnerability**.

## Downloads

Only download GeoPyth Companion from this repository's [Releases page](https://github.com/pythagorasg/geopyth-companion/releases). Copies shared elsewhere may have been modified.
