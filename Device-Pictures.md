# Pictures on a device

A photograph on a phone or a laptop: a map, a surveillance shot, a picture of a
document. It shows inside the message or mail it belongs to, it turns up in the
device's **Photos** app on its own, and a player can click it to open it full
screen.

Three steps, about five minutes the first time. There is no text editing and
nothing to strip out -- if you have done this before and remember a step with
Notepad in it, that step is gone.

> **Why it is not simply pasting an image link.** Arma cannot load a picture
> from a web address -- the engine refuses. So MCF goes round the back: you
> upload the picture as **text**, each player's game downloads that text, and
> rebuilds the image on their own machine. You do not need to understand any of
> it, but it is why step 1 exists.

---

## What you need

- Your picture as a **JPEG** -- see [Size and quality](#size-and-quality).
- Somewhere on the internet to put a text file. **GitHub** is free and is what
  this page uses. Anything else that serves a file works too; see
  [Somewhere other than GitHub](#somewhere-other-than-github).

## Step 1 -- turn the picture into text

Go to **<https://base64.guru/converter/encode/image>**, choose your file, press
**Encode**, and **download the result** as a `.txt`.

That is the whole step. If the output begins `data:image/jpeg;base64,` you can
leave it exactly as it is -- MCF recognises that header and steps over it. You
do not have to open the file, and you do not have to add anything to it.

## Step 2 -- put it on GitHub

1. On <https://github.com>, press **New repository**. Call it anything --
   `mission-pictures` will do. Set it to **Public**. Create it.
2. **Add file -> Upload files**, drag your `.txt` in, and **Commit changes**.
3. Click the file in the list, then press the **Raw** button at the top right.
4. Copy the address out of your browser's address bar. It looks like this:

```
https://raw.githubusercontent.com/yourname/mission-pictures/main/truck.txt
```

That address is your link. Two things decide whether it works:

- It has to say **`raw.githubusercontent.com`**. A normal `github.com/...` link
  serves a whole web page wrapped around your text, and the game cannot use it.
  The **Raw** button is what gets you the right one.
- The repository has to be **Public**. A private one answers "not found" to
  every player.

## Step 3 -- paste it into the game

In Game Master, open the phone or laptop, go to the message, mail or note the
picture belongs to, and press **EXTRAS** -- on the laptop it is the picture
button in the window's own toolbar.

There is one row, called **Picture**. Open it, paste your link, apply -- and the
picture is there.

The field is titled *Picture -- raw link to the .txt*, and that title is the
whole test. If what you are about to paste is the address of the converter
website, or a `github.com` page, it is the wrong one. Go back to step 2.

Mission makers can put the same link in a device profile instead, in
`MCF_DeviceProfiles.conf`, so every phone built from that profile carries it.

## Size and quality

**Up to about 3 MB of picture**, which is more than a phone screen or a full
screen photograph will ever need. Two things are worth knowing:

**JPEG, not PNG.** The same map as a PNG was 2.0 MB and as a JPEG at quality 90
was 307 kB -- seven times smaller, at full resolution, and you cannot tell them
apart on a screen in game. PNG is the wrong format for a photograph or a map;
save it as JPEG and the size question mostly disappears.

**A big one takes a moment to appear, and that is all it does.** The picture is
rebuilt a slice at a time, a few milliseconds per frame, so nothing stutters
however large it is. Measured: a 409 kB photograph at 1800x1049 was on screen
a third of a second after it arrived; the largest MCF accepts takes a couple of
seconds. Each player only ever waits once, because it is then cached.

So resize for how it will be looked at, not to stay under a limit. Around
**1800 pixels wide** is plenty for something a player opens full screen.

## Changing a picture later

**Upload it under a new name and point the item at the new link.** Every player
keeps a copy of what they already downloaded, filed under the address it came
from, so replacing the file behind an address they have already used changes
nothing for them. `truck.txt` becomes `truck_2.txt`.

Those copies clean themselves up. Each player keeps about twelve megabytes of
the pictures they have seen most recently and older ones drop off, so a regular
on your server does not slowly fill their disk with every mission you have ever
run.

## Somewhere other than GitHub

Anything that hands out a file over **https** works: your own web server, a
static host, a file on a domain you already own. Three conditions:

- The link goes **straight to the `.txt`** -- no login, no download page, no
  "click here to continue".
- It is served over **https**.
- It is reachable by your players, not only by you.

GitHub is in this page because it is free, needs no server, and every player can
reach it.

## If the picture does not appear

- **Every player fetches it themselves.** Someone whose connection cannot reach
  the host sees the message without the picture -- which reads as a photo that
  has not loaded yet, not as an error.
- **The address of the converter, rather than of your file.** Easily done: you
  have just been on base64.guru, and that address is the one in your clipboard.
  The page answers the game with `200 OK` and a hundred thousand characters of
  HTML, so from the outside the fetch looks like it worked.
- **The link.** Open it in a browser. You should see nothing but a wall of
  letters and numbers. If you see a web page, you have a `github.com` link where
  you want a `raw.githubusercontent.com` one.
- **The log.** Every step writes an `[MCF]` line saying what it fetched, how
  many characters came back, and whether it decoded. Those lines usually name
  the problem outright.
