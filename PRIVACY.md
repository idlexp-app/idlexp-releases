<a href="PRIVACIDADE.md">Português</a> · <b>English</b>

# IdleXP privacy notice

Last updated: 30/11/2026.

**IdleXP has no server, no account and sends nothing to us.** Everything it keeps
stays on your computer, and what it reaches out to is Huntera itself — the same
site you would open in your browser. The exception is your choice: with the
HunteraTV in economy mode turned on, it also opens Twitch's own player, and
that has a section of its own further down.

IdleXP has no sign-up, no login of its own, no telemetry, no analytics, no
advertising and no tracker. There is no database on our side with you in it, because there is
no server of ours at all.

## What the app keeps, and where

Everything of yours lives in a single folder on your computer. Where that folder
is depends on the system:

| System | The folder |
| --- | --- |
| Windows | `%APPDATA%\idlexp` |
| macOS | `~/Library/Application Support/idlexp` |
| Linux | `~/.config/idlexp` |

Inside it:

| Folder or file | What it is |
| --- | --- |
| `Partitions/idlexp-account-{1..4}` | The four game logins — cookies and storage that **Huntera's own site** writes. IdleXP does not read your Huntera login: it only keeps the four apart, so that one account cannot see another. The one thing it looks for there is whether the account holds a Twitch login, for the HunteraTV in economy mode (see its section) |
| `settings.json` | Your preferences, and nothing else: the zoom, how many screens, the arrangement (grid or main), which accounts are in economy mode, whether the name-hiding eye is on, whether the HunteraTV in economy mode is on (`twitchEco`: not asked yet, yes or no) where you left the live's window (`twitchJanela`: position and size) and where the Grimoire's window was when you closed it, so it reopens in the same place (`grimorioVista`: the account's number, the mode, the tab and the selected hunt and monster), plus the date of the last cache cleanup (`cacheLimpoEm`: once a week the app deletes the game code the browser kept compiled, and nothing else) |
| `logins.json` | Only exists if you choose to save a login: each account's e-mail and password, encrypted by your system's vault |
| `grimorium.json` | The Grimoire's records, **per character, under the character's name**: a copy of the game's hunt catalogue, the vocation, the records, the sums of your sessions (time, experience, earnings, spending, kills per monster and the date of the last one), the total kills of each monster in the bestiary, the last character seen on each of the four accounts, and the hunts you told the Bestiary to ignore (one list for every character). It stays on your computer only and never leaves it |
| `grimorium-copias/` | Backup copies of `grimorium.json`, with the same contents: the one from before each update (the three newest stay), the one of each day the app wrote (the seven newest stay), and the one of a file the app could not read, kept instead of deleted. They stay on your computer only and never leave it |
| `sprites/` | A cache of the images the economy panel and the Grimoire show — monsters and items — downloaded from Huntera itself |
| `diagnostico.log` | A technical log of what the app did, for investigating a problem. See the section below |
| `Cache`, `GPUCache`, `Local Storage` and the other loose folders | What the embedded browser writes on its own for the app window: cached downloads and drawing, and its own preferences. The game logins are not in these — they are in `Partitions` |

**How the logins are stored.** The cookies in `Partitions` are written to disk **unencrypted**,
on all three systems. The Chrome browser encrypts its own with the system's protection; the
browser embedded in IdleXP ships with that encryption off, and it stays off on purpose: turning
it on would change how the four logins already saved are stored, and those must not be touched.
What protects the folder is your account on the computer — another account without
administrator rights cannot open it. Anyone using your account, an administrator, or a program
running as you can. If the computer is shared, each person should have their own account.

IdleXP takes up more space outside that folder, and none of it holds anything of
yours: the program itself, and wherever the update leaves what it already
downloaded.

| System | The program | The update |
| --- | --- | --- |
| Windows | `%LOCALAPPDATA%\Programs\IdleXP` | `%LOCALAPPDATA%\idlexp-updater`, with a copy of the installer that is used to download only what changed next time |
| macOS | the `IdleXP.app` you dragged into Applications | `~/Library/Caches/idlexp-updater`, with a copy of the downloaded package, and `~/Library/Caches/com.idlexp.app.ShipIt`, used while the app swaps itself |
| Linux | the `IdleXP.AppImage` file, wherever you left it | `~/.cache/idlexp-updater`, used while the update downloads |

We keep no payment method or anything of the sort. You type your game password on
Huntera's own page inside the app, exactly as you would in a browser, and it goes to
Huntera. **The one exception is your choice:** after a login that worked, the app asks
whether to save that account's e-mail and password. If you answer "Save", both go into
`logins.json`, encrypted by your system's own vault, never leave your machine and only
come back to fill in that account's login page. Without your yes, nothing is kept.

## Who the app talks to

- **`huntera.com.br`** — the game page, the read-only connection that follows the
  character in economy mode, and the images the panel and the Grimoire show.
- **Whatever login provider Huntera itself uses**, if the game sends you to an
  external service to sign in. The game picks that service, not us.
- **Twitch, only if you turn on the live in economy mode** or click "Watch now"
  in the HunteraTV window. See the next section.
- **GitHub, to ask whether a new version exists.** This happens every time the app
  opens, and only then. That request carries what any download carries — the IP
  address of your connection and which version was asked for — and, when there is
  a new version, also which version you have installed, so that only what changed
  is downloaded. Whoever may log that is GitHub, under its own terms. None of it
  reaches us, and the app sends along no information about you, your computer or
  your accounts — not even a number identifying your installation.

No other address. The app's interface fetches no font, icon, script or
advertising from anywhere: all of it is packaged inside the executable. What runs
inside Twitch's player is Twitch's, and it is described below.

**There is one thing the app asks YOUR browser to open, and only on your click:**
the support window has a button that hands `ko-fi.com/idlexp` to the system
browser, and stops there. IdleXP does not talk to Ko-fi and sends it nothing —
from that point on the conversation is between you and Ko-fi, under its own
terms. The address is written on screen before the click, and without the click
nothing happens.

## HunteraTV in economy mode

Huntera gives a stamina bonus while its official live plays inside the game.
Economy mode closes the game page, and the bonus used to go with it. That is why
the **HunteraTV** window (the HunteraTV button in the menu, with the Twitch
glyph) has the switch **HunteraTV in eco mode**. The app asks once, when the
first account enters economy mode. Off, none of this happens — unless you click
"Watch now" in that same window, which shows the same player.

On, and with at least one account in economy mode, the app plays Twitch's own
player, on Huntera's official channel, in a hidden window, muted and at the
lowest quality. While the video is really playing, the accounts in economy mode
tell Huntera so, once a minute — the same signal the game sends when the live
plays inside it. It is the only message the app sends to the game besides the
ones that keep it connected. It is not a game action, and Huntera authorized it.

**The player watches with your Twitch account.** To link Twitch to the game, you
signed in to it inside Huntera, and that login stayed in the IdleXP account where
you did it. The app looks, in the four accounts, for whether a Twitch login
exists and which user it belongs to — every 15 seconds, even with the switch
off, so the HunteraTV window knows whether it can open the live; that check stays
on your computer — and copies the login of one of them into the player. The copy lives in memory only, in a session apart from the four
accounts, and is gone when the app closes: the player writes nothing of Twitch's
to disk. With no Twitch login in any account, nothing plays.

**What Twitch receives** while the player is open is what it would receive from
you watching the live in a browser, signed in:

- the IP address of your connection;
- the embedded browser's identification, which carries IdleXP's name and
  version;
- your Twitch login (the cookies copied above);
- whatever Twitch's own scripts measure inside its player, including audience
  measurement and advertising. They are Twitch's, they run only inside that
  window, and the app does not pick them.

None of it goes through us. No value of that login goes to `diagnostico.log`, to
a page of the app or out of your computer, except to Twitch itself. What Twitch
does with what it receives is between you and Twitch, under its own terms.

**How much internet it uses:** about 4 MB when the player opens, and then about
0.3 Mbit/s — about 140 MB per hour, for as long as an account is in economy mode.
Measured on 29/11/2026.

**To turn it off:** HunteraTV (the button in the menu) › HunteraTV in eco mode. The hidden player
closes right away.

## About `diagnostico.log`

It is the file we ask for when you report a problem, and it deserves to be
described in full:

- It is written **always**, not only when something goes wrong.
- It has a 2 MB ceiling. Past that, the old one becomes `diagnostico.log.1` and
  the app starts over — it does not grow forever.
- It records what the app did: accounts opening, entering and leaving economy
  mode, connection errors and error messages Huntera returned.
- It does **not** record the body of the game's responses, nor any password,
  cookie or anything that would let someone into your account.
- **It does record your characters' names.** That is on purpose: without knowing
  which account a line belongs to, the file is useless for investigating
  anything. Note that the eye that hides names covers the screen and the game,
  but does **not** cover this file — it is for support, not for streaming.
- **It is never sent anywhere.** It stays on your computer. If you want us to see
  it, you are the one who attaches it.

## The character name

The name on each card is read from the game, live. You do not choose it, and it leaves the
screen along with the session — that is how the app knows which accounts are
online. In files it lives in two places: `diagnostico.log` (see above) and
`grimorium.json`, where the Grimoire keeps each character's records under that
name, on purpose, so the history outlasts the session. That file also stays on
your computer only. The eye in the toolbar blacks that name out on the four cards, on the
economy panels and inside the game page too, for whoever is about to take a
screenshot or stream.

## How to erase everything

Close IdleXP and delete the data folder from the table above — `%APPDATA%\idlexp`
on Windows, `~/Library/Application Support/idlexp` on macOS or `~/.config/idlexp`
on Linux. That removes the logins, the preferences, the cache, the log and the Grimoire's records in one
go — **and signs all four accounts out.** Removing the app does not delete that
folder, on purpose: someone who uninstalls in order to reinstall should not have
to sign in four times again.

Removing the app differs per system: on Windows, uninstall from Settings › Apps;
on macOS, drag `IdleXP.app` to the Trash; on Linux, delete the `IdleXP.AppImage`
file. The update folder, where there is one, can be deleted by hand at any time —
next time around the app downloads the whole file.

## LGPD

We carry out no processing of your personal data, because nothing leaves your
computer in our direction. What Huntera collects while you play is between you
and Huntera, and their privacy policy applies. With HunteraTV on, the same
goes for Twitch and its policy. (LGPD is Brazil's general data
protection law, the statute IdleXP is written to comply with.)

IdleXP is not affiliated with Huntera — see the [license](LICENSE.en.txt).

## If this notice changes

A future version of the app may come with a different notice. The date at the top
says which one is current, and the version published with each release is the one
that applies to it.

## Contact

Questions about this notice go to the issues of IdleXP's official repository:
https://github.com/idlexp-app/idlexp-releases/issues. They are public: do not
write a password, an e-mail address or your characters' names there. A security
problem is reported privately, through the Security tab of the same repository.
