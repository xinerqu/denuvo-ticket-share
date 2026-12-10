[中文](README.md)

# Ticket Tool

Denuvo-protected games ask Steam for an authorization ticket (AppTicket, sometimes called ETicket) when they start. That ticket is already sitting on your own machine — nobody else can reach it. This tool does one job: drop the ticket into a shared pool so someone else can pull it down, import it locally, and launch the same game on their own PC.

It doesn't crack anything. Tickets come from games you already own, pulled straight off your local Steam install. Whether an imported ticket actually works depends on [OpenSteamTool](https://github.com/huanyuejue/OpenSteamTool) being installed on that same machine. That's a community project and doesn't ship with this tool.

## Download

[Latest release](https://github.com/xinerqu/denuvo-ticket-share/releases/latest)

One exe, about 2.8 MB, x64, built with MinGW, GUI subsystem. No installer, no runtime dependencies. Drop it anywhere and double-click. Your antivirus may flag it on first run (it isn't code-signed) — allow it once.

![Main window](docs/en-main.png)

## What you need first

- Windows 10 or 11, 64-bit.
- 64-bit Steam running and signed in.
- OpenSteamTool installed and actually working against your current Steam build.
- The game already unlocked on your machine, with the game files installed. A ticket covers authorization, not the game itself.

## Using it

The interface is bilingual, Chinese and English. Switch languages in the top right; it follows your system locale by default. The window's close button doesn't quit — it hides to the tray. To actually exit, use the Exit button at the bottom left. The UI labels themselves are translated, so the button reads Exit in English mode.

**Share**

Type an AppID into the share field (say `2358720`), pick a mode, hit the button. The tool pulls the ticket off your local Steam right then and posts it to the pool. Three modes, pick one:

- **Public.** Anyone can import it.
- **Passphrase.** You set a 6-character code — letters, digits, symbols, case-sensitive — and the other person has to get it right.
- **Swap.** You name an AppID you want in return. Only someone offering a ticket for that game can take yours. Both sides have to go through for it to count.

**Request**

For when you don't have a ticket to give. Enter an AppID and post a request, and it shows up on the pool as "someone is asking." The moment anyone shares that game, your request disappears on its own and the ticket lands in your Available list. One request per PC every 30 minutes.

**Import**

Pick an entry in the Available list and import it. If it's passphrase-protected, put the 6-character code into the passphrase field below first. Then just launch the game.

**Browse what you can share**

No need to memorize AppIDs. Click the browse button and you get a list of games on this machine that can produce a ticket. Double-click a row to share it directly. Game names are fetched server-side from Steam's store API, Chinese names where they exist.

![Browse shareable](docs/en-owned.png)

**Withdraw / delete**

Right-click an entry in the list to remove a share or a request you posted. It's gone for everyone once you do.

## TTL and slots

Every share in the pool lives for 30 minutes, then drops off. While the tool is running, anything **you** posted gets renewed in place every 20 minutes — not re-posted, just extended, which is why your own entries show as "sharing continuously" instead of a countdown. One more renewal happens on exit. Close the program and it stops renewing; 30 minutes later it's gone.

If a single ticket gets imported and actually launched the game on 5 different machines within 24 hours, the entry is marked "slots full." That's informational only — nothing is deleted, and you can still import it. What consumes a slot is launching the game, not importing the ticket, and each slot frees up 24 hours after it was taken.

Updates are built in. When the server has a newer build, a "new version available" button appears in the top right; one click downloads it, verifies the SHA256, swaps the exe and restarts. No manual downloads. If the server marks the update as mandatory, the button is greyed out and you get a dialog instead.

There's also a maintainer-only admin mode that needs a separate key file. Regular users don't need it.

## Troubleshooting

**The game says authorization failed after importing.**

Check three things in order: is OpenSteamTool running, is the game actually unlocked on this machine, and has the ticket expired. Past 30 minutes, just import another one.

**An entry in the list vanished.**

Either its 30 minutes ran out or the person who posted it pulled it. Refresh — there's usually another one.

**I forgot the passphrase.**

Only the person who posted it knows it. Ask them, or pick a different entry; there's normally more than one ticket per game floating around.

**There's an update banner at the top.**

Click it. It downloads and swaps itself. If the button is greyed out, that build is mandatory — you won't reach the server without it.

**The window is gone.**

It's in the tray. Check the notification area at the bottom right, possibly collapsed under the `^` arrow. Double-click the icon.

## Disclaimer

This program does one thing: move your own authorization tickets between games you legitimately own. Before using it, check that doing so is allowed under the laws where you live and under the Steam Subscriber Agreement. The author isn't responsible for what you do with it.
