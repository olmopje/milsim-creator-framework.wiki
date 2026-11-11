# The website

An optional website for your unit. The connection belongs to
[Core](Module-Core), so every module can use it: [Identity](Module-Identity)
sends characters and squads, [AI](Module-AI) conversations,
[Intelligence](Module-Intelligence) device contents, [Stealth](Module-Stealth)
its settings. You do not need it: every module works fully without one, and
nothing is lost by leaving it out.

This page describes version **0.7.4**.

> **Coming from 0.7.2 or older?** 0.7.3 and later are signed with a new key, so **Admin > Updates** cannot fetch it. Install the newest version by hand once (FTP: upload `mcf-web-ftp-<version>.zip` over your `mcf/` folder; Windows: run `install-mcf-web.ps1` again on the same folder). Config and data stay. Update the game mods too.

> **The website is new.** It works, but it has had less testing than the game
> modules.

## What it does

**For players.** Every player makes an account on the site and links it to his
game identity once. After that he sees his characters and their service
records: the papers, time played and deployed, kills, deaths, distance, wounded
treated, time per squad — per server and added up.

**For Game Masters.** Squads and roles, item rules and the four parts of
Identity can be edited on the site instead of in the game — per server, and per
scenario on that server. Each server also gets a **library of presets**.
Changes travel both ways: what you change on the site arrives in the game, and
what a Game Master changes in the game shows on the site.

**For admins.** Add game servers, see when each was last heard from, manage
accounts, release a linked game identity, and give people Game Master rights on
a server.

**It works on rented game servers too.** The game server talks to the website,
never the other way round. So the game server does not have to be reachable
from outside; it only has to be able to reach your site.

## Linking your game identity

1. In game, open the **character screen**. If the server has a website there
   is a **WEBSITE** panel: press **GET CODE**.
2. A code like `K7Q-4QX-92Z` appears. It works once, for ten minutes.
3. On the website, sign in and type the code on your page.

That is it — your characters appear on the site. A game identity can only be
linked to **one** account. To move it to another account, an admin has to
release it first.

When you delete a character in game, the site keeps it as **decommissioned**,
greyed out with the date. An admin can remove it for good.

## Game Masters on the website

An admin gives an account **Game Master rights for one server** on the Admin
page. That account then sees the server's Game Master pages:

| Page | What you do there |
|---|---|
| **Scenarios** | The scenarios this server has run. The list fills itself; the one running now is marked. Pick one to edit it. |
| **Squads & roles** | Per side: squads and their roles, places, kit choice and item rules — the same as in game, including the ten common roles and the standard squad. |
| **Item rules** | Every item the server actually has, mods included, in a searchable list. Allow, deny, or set a limit. |
| **Setup** | The four parts of Identity, on or off. |
| **Presets** | Save a scenario's setup as a preset, load a preset into a scenario, upload or download a preset file. |
| **Sync** | What was sent and received, and any conflicts. |
| **Devices** | The phones and laptops of [Intelligence](Module-Intelligence): a library of device contents, written, published and imported here. |
| **Conversations** | The [AI](Module-AI) conversations. See [Conversations](#conversations) below. |
| **Settings** | Module settings per scenario. See [Settings pages](#settings-pages) below. |

A few things worth knowing:

- **Squads you save on the site go into the draft**, the same as in game. Tick
  *make live now* when saving if players should get them straight away.
- **Role kits are built in game**, in the kit editor, because only the game
  can check what really fits. The site shows which roles have one.
- **The item list comes from the game server.** When it starts, the server sends
  the site everything it can carry, so a new mod shows up after a restart.
  A dedicated server cannot always translate item names; until a Game Master
  opens **MCF Setup** in game once, the site shows names made from the file
  names.
- **When both sides changed the same thing**, nothing is merged quietly. The
  site keeps the game's version aside as a conflict, and the Sync page lets you
  choose: **take the game's** or **keep the site's**.

A few more pages appear when a few extra MCF modules are installed on the site.
Those modules exist to test the MCF modules together on one server; they are
not meant for milsim use and are not described here.

### How fast changes arrive

The game server asks the site for changes **when it starts, every two minutes,
and when a Game Master presses SYNC NOW** on the **Sync** tab of MCF Setup.
Changes a Game Master makes in game reach the site a few seconds later.

## Conversations

**Conversations** on a server's Game Master pages is the
[AI](Module-AI) conversation editor, the same conversations a Game Master gives
people in game.

- **A new conversation never starts empty.** The start screen asks *Who is this
  person?* and offers presets: the built-in ones (Villager, Guard or checkpoint,
  Empty), the ones the game's modules report, and your own. A module's preset
  needs that module on the server; until the server reports it, the preset says
  what it needs.
- **The editor is written in sentences**: *Go to*, *Trust is at least*, *Fear is
  at most*, *He remembers*, *Tell the mission*, *with the reason ...*.
- **Look at this** lists what is probably wrong — a step nothing leads to, a
  step with no way out, an action or gate the game does not know — with a
  **Show me** button. Problems that would break it in game stop it from being
  published.
- **Try it** plays the conversation the way a player sees it. You can pretend
  the player has more or less trust and fear. Nothing runs and nothing is saved.
- **Actions and gates are drop-downs** once the game server has reported which
  ones it knows (it does so about 20 seconds after it starts). Before that they
  are plain text fields.
- **Save as preset** keeps one of yours (up to 16) for the next person.
  Presets can be exported and imported as a file.

Only published conversations reach the game. The game reads them at the next
sync round and keeps a copy, so they are still there after a restart.

## Settings pages

**Settings** on a server's Game Master pages has one page per module, per
scenario. Each row shows the module's own value beside yours; a row you leave
empty keeps the module's value.

| Module | Read by the game |
|---|---|
| [Stealth](Module-Stealth) | **Yes, live.** A change is in the game within one sync round (two minutes, or at once with SYNC NOW), and the server writes it into its own settings file. |
| Core, AI | **Not yet.** The page says so; what you save is kept for a later version. |

## Player profile

Every player has a profile page, `/profile/<id>`. Its overview is the
character card from [Identity](Module-Identity). The page only draws the parts
the game server actually reports, so a server that runs only the modules on
this wiki shows the overview and nothing empty.

---

# Installing it

## What you need

- A web host with **PHP 8.1 or newer** and a **MySQL or MariaDB** database —
  ordinary shared web hosting is enough. A small SQLite database works too,
  where the host allows it.
- PHP extensions: `pdo_mysql` (or `pdo_sqlite`), `mbstring`, `json`,
  `session`. The update button also needs `sodium`, `zip` and `curl`.
- **HTTPS** is strongly advised, because passwords and server keys travel to
  the site.

Or a **Windows server** of your own, where the installer sets everything up
for you.

## Downloads

Everything is on the
**[Releases page](https://github.com/olmopje/milsim-creator-framework/releases)**
of the MCF repository. Website releases are tagged `web-v<version>`, for example
`web-v0.7.4`. Each release has the installers, the site itself, and a
signature for every file. The commands below name 0.7.4; put in the newest
version from the Releases page.

## Three ways to install

| You have | Use |
|---|---|
| A Windows server you control (a VPS, a dedicated server, the game server's own machine) | The PowerShell quick install |
| Shared web hosting with FTP and a control panel | The FTP package |
| Shared hosting, and you would rather not unpack zips by hand | The one-file installer `autoinstall.php` |

### 1. Windows server: one line in PowerShell

Open **PowerShell as Administrator** and run:

```powershell
irm https://github.com/olmopje/milsim-creator-framework/releases/download/web-v0.7.4/install-mcf-web.ps1 | iex
```

It downloads and sets up everything the site needs — PHP, a web server, the
site and its database — in `C:\MCF-Web`, as Windows services that start by
themselves. At the end it prints the site's address and the admin login.

To pass options, download the script first and then run it:

```powershell
irm https://github.com/olmopje/milsim-creator-framework/releases/download/web-v0.7.4/install-mcf-web.ps1 -OutFile install-mcf-web.ps1
powershell -ExecutionPolicy Bypass -File .\install-mcf-web.ps1 -AdminUser yourname -Domain mcf.example.org
```

| Option | What it does |
|---|---|
| `-AdminUser`, `-AdminPassword` | The first admin account. Without a password one is made up and printed. |
| `-Domain` | Your domain name. The site then gets HTTPS by itself. |
| `-Database mariadb` | Use MariaDB instead of the default SQLite. |
| `-InstallDir` | Somewhere other than `C:\MCF-Web`. |
| `-Uninstall` | Remove it again. Your data stays, unless you add `-PurgeData`. |

Running the script again later updates and repairs the site; your data and
accounts are kept.

### 2. Shared hosting: the FTP package

Download `mcf-web-ftp-<version>.zip` and unzip it on your PC. Inside are the
site (the folder `mcf/`) and **INSTALL-FTP**, the step-by-step instructions.
In short:

1. In your host's control panel, create a MySQL database and a user for it.
2. Upload `mcf/` with your FTP program. Best is to point your domain at
   `mcf/public/`. If your host cannot do that, upload the contents of `mcf/`
   into the web root instead — the included `.htaccess` keeps the private
   folders closed (this needs Apache or LiteSpeed, which most shared hosts
   use).
3. Open `https://your-site/install.php`, fill in the database details and
   choose your admin name and password.

### 3. Shared hosting: `autoinstall.php`

Upload only `autoinstall.php` to the folder that should hold the site, and open
it in your browser. It shows a one-time code first, so nobody else can use it.
It checks your host, downloads the newest release from GitHub (or lets you
upload it), checks the signature, unpacks it, and then sends you to the site's
own installer.

## Connecting the game server

1. Sign in on the site and open **Admin**. Add a game server.
2. The site shows the server's **key — only once**. Copy it.
3. On the game server, open `$profile:MCF/core/website.json` and fill in
   two lines (the file is made the first time the server starts with MCF Core):

   ```json
   "backendUrl": "https://your-site",
   "backendKey": "<the key>"
   ```

4. Restart the game server.

The game server's log then says:

```
[MCF] website: on (https://your-site) -- settings from ...
```

Set it up before in Identity's `settings.json`? That still works: the first
start copies the two lines into `website.json`.

Leave both empty and the website is off — that is the default. See
[Troubleshooting](Troubleshooting#the-website-does-not-get-anything) if nothing
arrives.

## Updating

Open **Admin > Updates** and press **Check for updates**. The site asks GitHub
for the newest release, shows what is new, and installs it with one button.

- It only installs releases **signed by the MCF maintainers**. Anything else is
  refused before a single file changes.
- It backs up its own files first, and puts the old files back if something
  goes wrong. With a MySQL database, back the database up yourself in your
  host's panel first — the page asks you to tick that you did.
- Your settings and data are never touched.
- It only installs a release that is **newer** than the one you have. While it
  works, visitors see an "updating" page.
- Backups go to `data/backups/`; the three newest of each kind are kept. Every
  step is written to `data/updates/update.log`. To go back by hand, unpack the
  newest `code-*.zip` from the backups.
- New database tables come with a release as **migrations**. They are applied
  once each, during the update, or on the next page view after a hand update,
  or from **Admin > Site > Migrations**. 0.7.3 brings two, so back up the
  database before this update.

The site checks the MCF repository's releases on GitHub. In `config/config.php`,
`update.repo` set to `''` turns the check off (uploading still works).

Host has no outgoing internet? Download `mcf-web-<version>.zip` and its `.sig`
from the Releases page and use **Upload a release** on the same page.
