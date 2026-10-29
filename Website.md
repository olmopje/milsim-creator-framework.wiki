# The website

An optional website for your unit, made to go with [Identity](Module-Identity).
You do not need it: Identity works fully without one, and nothing is lost by
leaving it out.

> **The website is new**, like Identity. It works, but it has had less testing
> than the game modules.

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

### How fast changes arrive

The game server asks the site for changes **when it starts, every two minutes,
and when a Game Master presses SYNC NOW** on the **Sync** tab of MCF Setup.
Changes a Game Master makes in game reach the site a few seconds later.

---

# Installing it

## What you need

- A web host with **PHP 8.1 or newer** and a **MySQL or MariaDB** database —
  ordinary shared web hosting is enough. A small SQLite database works too,
  where the host allows it.
- **HTTPS** is strongly advised, because passwords and server keys travel to
  the site.

Or a **Windows server** of your own, where the installer sets everything up
for you.

## Downloads

Everything is on the
**[Releases page](https://github.com/olmopje/milsim-creator-framework/releases)**
of the MCF repository. Website releases are tagged `web-v<version>`, for example
`web-v0.3.1`. Each release has the installers, the site itself, and a
signature for every file.

## Three ways to install

| You have | Use |
|---|---|
| A Windows server you control (a VPS, a dedicated server, the game server's own machine) | The PowerShell quick install |
| Shared web hosting with FTP and a control panel | The FTP package |
| Shared hosting, and you would rather not unpack zips by hand | The one-file installer `autoinstall.php` |

### 1. Windows server: one line in PowerShell

Open **PowerShell as Administrator** and run:

```powershell
irm https://github.com/olmopje/milsim-creator-framework/releases/download/web-v0.3.1/install-mcf-web.ps1 | iex
```

It downloads and sets up everything the site needs — PHP, a web server, the
site and its database — in `C:\MCF-Web`, as Windows services that start by
themselves. At the end it prints the site's address and the admin login.

To pass options, download the script first and then run it:

```powershell
irm https://github.com/olmopje/milsim-creator-framework/releases/download/web-v0.3.1/install-mcf-web.ps1 -OutFile install-mcf-web.ps1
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

Host has no outgoing internet? Download `mcf-web-<version>.zip` and its `.sig`
from the Releases page and use **Upload a release** on the same page.
