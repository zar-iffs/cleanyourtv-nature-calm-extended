# Nature Calm Extended

60 calm nature photos as wallpapers for the [CleanYourTV](https://github.com/Gathin23/cleanyourtv) launcher
(`com.gathin.tvhome`). A new one every few minutes, in random order, with its place and photographer shown
under the top buttons.

![Overview of the 60 wallpapers](preview/overview.jpg)

## Where this comes from

- This is a personal collection built on the **Nature Calm** theme of [CleanYourTV](https://github.com/Gathin23/cleanyourtv)
  by Gathin. Pictures `001` to `012` and `theme/config.json` are the original theme's, unchanged.
- Pictures `013` to `060` were added later from Wikimedia Commons, plus three CC0 pictures from rawpixel and StockSnap.
- This project is not affiliated with, or endorsed by, CleanYourTV, Gathin or any of the photographers.

## Licences (please read)

- **The photographs are not MIT.** Each one stays under its own licence, mostly CC BY-SA 4.0, with some
  CC BY, CC0 and Free Art License 1.3. Who took each one, where it came from and under which licence is in
  [`theme/CREDITS.md`](theme/CREDITS.md).
- Every picture was modified: cropped to 16:9, resized to 1920x1080 (or slightly smaller to stay under 300 KB)
  and darkened toward the left and bottom edges, and for some a little at the top, so the clock, the date and the
  dock stay readable. Adaptations of CC BY-SA and Free Art pictures stay under the same licence.
- The CleanYourTV files (`theme/config.json`) are MIT licensed: see [`LICENSE-CleanYourTV-MIT.txt`](LICENSE-CleanYourTV-MIT.txt).

## Use it

1. Install the CleanYourTV launcher on your TV as described in its repository.
2. Push the `theme` folder with its tools, for example on Windows:
   `.\tools\theme.ps1 -TvHost <your TV's IP> <path to the theme folder>`
3. `theme/config.json` is the original Nature Calm configuration (a new picture every 5 minutes, shuffled).
   To change the interval, set `wallpaper_rotation_minutes` (0 turns it off, 1 is the fastest).

`theme/wallpapers/captions.txt` lists a caption for each picture ("Place - Photographer").
