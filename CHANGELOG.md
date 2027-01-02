# Changelog

All notable changes to GeoPyth Companion are listed here.

## [1.1.0-test.5] - 2027-01-02 (test version)
For testing. See the [testing guide](docs/TESTING.md). It becomes 1.1.0 when it has been tried in the game.
### Added
- Live numbers from the game itself, through Star Citizen's official telemetry (Alpha 5.0 and later): balance, place, ship, quantum travel and tracked contract. Off until you turn it on. It only listens, and nothing leaves your computer
- Goals, a new page. Pick what you want to craft or get from Wikelo, write what you have, and see what is missing and where each material comes from
- Executive Hangar clock with its five lights, Comp-Board checklist and Contested Zone timers. You set it once from what you see at the door
- A short guide on every page. It opens the first time you visit the page, and the ? Guide button brings it back
- Rest the mouse on any button for three seconds and it tells you what it does, in all six languages. Can be turned off in Settings
- ✕ Clear on every screen: empties what you chose or typed there. Saved things stay. Goals also has "Clear my goals", with Undo
- Settings > Keys: choose the key that opens the app and the key for scanning. Click the box and press the keys
- Read your ships from the ASOP: every ship, where it is and whether it needs a claim, into My stuff
- Read your blueprints from the fabricator: press Start, scroll through the list in the game, and check the names before they are saved
- Executive Hangar: a button to reset the clock, with Undo
- Hauling & refinery, a new page. Hauling puts the stops of your contracts in the best order for your hold, and tells you what to load and unload at each one. Cargo contracts come in from Game.log by themselves
- Refinery jobs with a clock, the best refinery for your load, and where the refined ore sells best. A job turns ready when the game says so
- A widget that stays over the game: next hauling stop, a pinned trade route or shopping list, refinery jobs and timers. The mouse goes through it
- Ship builder: share the power between weapons, engines, shields and the rest, by hand or with one button for combat, travel, mining or staying quiet. It warns you when power or cooling isn't enough
- Ship builder: copy a build as a code or as text, and open the codes others send you
- Mining: a screen scanner reads the scanner number and names the ore, with a button or a hotkey. It uses an ordinary screenshot that never leaves your computer
- A page for your phone or tablet on your home Wi-Fi: next stop, refinery clocks, shopping list and price search. Off until you turn it on, and only the link in the QR code opens it
- Test versions tell you about newer test versions and install them with the same button. Finished versions only offer finished versions
- The installer finds earlier copies, also ones you unzipped somewhere, and removes them if you agree. It asks whether your history and the rest of your data stay, and where to install. Updates from inside the app ask nothing and stay in the folder you chose
- Uninstalling asks whether your data stays
- An installer, and updates with one button: the app downloads the new version, checks it, installs it and opens again. Settings, history and builds stay
- Help for all the new pages
- Ship builder: change every part one by one on the page itself, with the same list as in Search
- The version number shows at the top right
### Fixed
- The app stays fast however long you have played: while the game runs it handles only the new events, not the whole history again
- Blueprints everyone has from the start now count as yours
- Blueprints are now found in all the old logs on your PC, not only in the last 90 days
- Blueprints you received before your oldest game log can be marked by hand, on the blueprint or with ✓ in Goals > Crafting
### Changed
- When the game's servers are in planned maintenance, the top bar says "server maintenance" in yellow instead of "server problem"

## [1.0.3] - 2026-12-31
### Changed
- Trade: the cargo and budget limits start switched off. Choosing a ship or typing an amount switches them on, and emptying the box switches them off
- Trade: the budget gets its thousand separators while you type, and you can type 200k or 1.5m
### Fixed
- Trade: the ship menu showed another ship with the same cargo size after you chose one
- Menus: choosing again in the same menu replaces the old choice when you type
- Trade: the table changes language together with the app

## [1.0.2] - 2026-12-31
**First public release.** The versions below were test versions.
### Added
- Ships show every part they carry from the factory: power plants, coolers, shields, quantum and jump drives, radar, weapons, turrets, missiles, flight blades, ship modules, mining and salvage gear
- Click a part to see only what fits in its place, with numbers, prices and shops. Parts you can only craft are at the top in blue, military parts are green, and every other class has its own soft color
- Best build with one click: with blueprints, only with the blueprints you have, or without blueprints
- Ship builder, a new page: your builds are kept there with the totals before and after, a shopping list by place with prices (cheapest, or fewest stops), and the materials for what you craft
### Changed
- If the wiki asks the app to slow down, it waits and tries again

## [1.0.1] - 2026-12-30 (test version)
The numbering starts again here, after 1.8.0.
### Added
- Mining: where each ore is found, with the best places first; which ships, vehicles or tools can mine it; the mining heads, modules and gadgets compared for that ore, and where each is cheapest
- Ships: crew positions one by one (pilot, co-pilot, turrets, engineers, other stations), with passenger seats and beds shown apart
- Every menu can be typed in: it narrows down as you type
- Three styles for buttons and menus: Solid, Cockpit and Soft
- Drag the line between the list and the details to change their width
- Trade routes: click a column title to sort by profit, distance or anything else
- The ✕ button closes the app. A setting keeps it running next to the clock instead
- Hidden with the hotkey, the app keeps its button on the taskbar
- A large link to Citizen Starter Guide in every blueprint
### Changed
- The number of crew counts the ship's real posts. Beds no longer count
- Menus are colored to match the theme instead of white

## [1.8.0] - 2026-12-30 (test version)
### Added
- Search: every button and menu lists everything without typing, with a count and "Show more"
- Ships: photo, colored type tag, full crew, containers, landing pad, size, mass, same series and loaners; menus by type (salvage, mining, medical and so on) and by full crew
- Shops & places: pick a shop to see all it sells, rents and buys
- Distance from you in every "where to buy", and "Nearest first"
- A calculator in the search box
- Trade: distance, stock and demand, lowest stock, container size, searching without a cargo or budget limit, and My trades, your own trades from the log with cost and profit
- Mining: type the scanner number to learn the ore and the number of rocks
- My stuff: **Live**, which keeps only what the log proves is still there; menus for type and location, sorting, refresh, several entries at once, new types Food & medical and Tool
- History: money earned, spent and per hour for each session, and the contracts you are on
- Share the loot between friends
- Windows messages for new blueprints, refinery orders and contracts; game server status; news of new versions
- Start with Windows, quit with the game, keyboard shortcuts
- Help explains every page and button, and can be searched
### Changed
- Buttons light up under the mouse, sink when pressed, and stay filled when chosen
- The light theme is a soft silver with a dark side menu instead of plain white
- If prices can't be downloaded, the app tries again by itself
### Fixed
- My stuff follows each object by its number, so gear you put on again no longer stays listed in a warehouse
- Shops at stations showed only the station's name. They now show which shop it is

## [1.7.0] - 2026-12-30
### Added
- Blueprints in Search: materials, crafting time, which missions give them and with what chance, and what dismantling returns
- "You can craft with this" for every material, and the blueprint inside every item that can be crafted
- Items no shop sells (loot and rewards), looked up on the Star Citizen Wiki
- Ships: production status, focus, pledge price and links to the official RSI page, wiki, brochure and trailer
- Links to each blueprint on Citizen Starter Guide

## [1.6.0] - 2026-12-30
### Fixed
- The overlay hid itself when a fullscreen game grabbed the focus back. It now stays in front, checked on Windows with every build
### Added
- Trade: search a commodity, pick a start and a destination (station or system), and see every commodity, including recycled materials
- My stuff fills itself from Game.log: ships and where they are, stored and bought items, ship storage and unsold cargo
- A message when the game's exclusive Fullscreen covers the overlay, and overlay.log for finding problems
### Changed
- The default hotkey is F3. A hotkey you already set stays as it is

## [1.5.1] - 2026-12-30
### Fixed
- Enemy ships you destroyed now show and count as kills in Combat, not only in Ships
- Enemies that crashed while fighting you are counted when your mission counts them
### Added
- Card with your kills in the last 7 days

## [1.5.0] - 2026-12-30
### Added
- Specifications in Search, from the Star Citizen Wiki API: DPS, damage, fire rate, range, power draw and cooling for weapons; damage reduction for armor; shields, quantum drives, power plants and other ship parts
- Specifications for ships: crew, cargo, size, shield, pilot DPS, speeds, quantum range and insurance times

## [1.4.0] - 2026-12-30
### Added
- History reads Star Citizen 4.10 and 5.0 logs: cargo trades, quantum arrivals, deaths, finished refinery orders, rewards, completed objectives, boarded ships and jurisdictions
- Bugs view in History: crashes, failed purchases and the errors the game reports about itself
- Cargo names from the Star Citizen Wiki
- Start-up screen with the legal notice
- Help tab with short instructions, an About section and credits
### Changed
- The first run reads the last 90 days of log backups instead of 28
- Cleaner names for shops, stations and computer-flown ships
### Fixed
- Game version was empty in Sessions
- Notices written over several lines were skipped
- Shader cache logs were counted as play sessions

## [1.3.3] - 2026-12-30
### Changed
- Clearer Greek column title in History

## [1.3.2] - 2026-12-30
### Changed
- New logo: a triangle with a planet ring

## [1.3.1] - 2026-12-30
### Added
- Real in-game names for many more places, ships and weapons in History, from the all-slain project (MIT)
- THIRD-PARTY-NOTICES.md with the licenses of included work

## [1.3.0] - 2026-12-30
### Added
- New name and logo: GeoPyth Companion (previously Verse Companion). Saved data is carried over
- History tab: travel, sessions, combat, ships and transactions, read from Game.log and the last 4 weeks of its backups
- Categories, filters and totals for transactions; three ways to delete history
- Finds Star Citizen automatically, or asks you to start the game or choose its folder
- Six languages: English, German, French, Spanish, Italian and Greek
- Built-in player nicknames in every search
- "Here" button in My stuff, and a "may be lost" tag when a ship was destroyed

## [1.2.0] - 2026-12-30
### Added
- The overlay fills the game (or screen) with small margins on the left, right and bottom; the margin size can be changed in Settings
- Black, Grey and White themes, switchable from the title bar or Settings
- Opacity slider in the title bar

## [1.1.0] - 2026-12-30
### Added
- Opens over Star Citizen in **Fullscreen** as well as Borderless
- Pressing the hotkey again, or Esc, gives focus straight back to the game
- Option to hide the overlay when you click back into the game

## [1.0.0] - 2026-12-30
### Added
- Search for weapons, armor, ship parts, ships, vehicles and commodities, with where to buy, sell or rent them
- Trade route finder based on cargo size, budget, system and legality
- Mining helper with refinery yield bonuses and the best places to sell, raw or refined
- My stuff: track where you left ships, weapons, crates and more, with backup export and import
- Notes, countdown timers with Windows notifications, and a stopwatch
- Global hotkey, tray icon, offline cache of UEX Corp data
