# Project Fiero

The website for Project Fiero, a 1988 Pontiac Fiero Formula that sat for 25 years and is being brought back to the road in Phoenix, Arizona.

## Pages

- **Videos** (home): search every build video from YouTube, TikTok and Instagram, plus a suggestion box
- **Story**: the car, the spec sheet, a short history of the Fiero Formula (facts checked against several sources) and the parts from partners
- **Photos**: photos of the car so far, tap one to see it bigger
- **Build**: where the build stands and what is coming next
- **Sponsors**: a card for each partner (what they gave the build, a short note about the company, and a link to their website), what partners get and decal zones. The home page has a small thank you strip that links to each partner. Partner links use `rel="sponsored"`. To add a partner, copy one of the `<li>` cards in the Sponsors page and the matching link in the home page strip. Only write facts from the company's own website.
- **Contact**: email and social links

## How it works

The whole site is one file, `index.html`, with no build step. It works on phones, tablets and computers.

To add a new video, open `index.html`, find the list that starts with `const V=[`, and add a line in the same format:

```
["YouTube","Video title","Dec 12, 2026","3:10","https://www.youtube.com/watch?v=...","search words"],
```

Each video card shows a picture from the `thumbs` folder. The file name comes from the video link: `yt-` plus the YouTube id, `tt-` plus the TikTok number, or `ig-` plus the Instagram reel id. Add two files for a new video:

* `thumbs/yt-VIDEOID.webp` at 640 by 360
* `thumbs/yt-VIDEOID-360.webp` at 360 by 203, a smaller copy for big screens with small cards

If a picture is missing, the card still works, it just shows no picture.

The suggestion box sends each idea straight to dossbray65@gmail.com through FormSubmit, without opening an email app.

## Photos

The main photo comes in a few sizes so every screen gets a file that fits. Phones get `photos/01-curbside-640.jpg` and up. Wider screens get `photos/01-curbside-wide-*.jpg`, a cropped strip that keeps the whole car and the person standing next to it in view.

Each full photo also has an `.avif` copy with the same name (for example `photos/03-heads-in.avif`). It is about 40% smaller and loads in the photo viewer for browsers that support it. If a photo has no `.avif` copy, the viewer falls back to the `.jpg` on its own.

## Printing

Printing any page leaves out the menus and buttons and ends with `qr.svg`, a QR code that opens the site, next to the site address. It only shows on paper.

## Follow the build

Instagram, TikTok and YouTube: @project_fiero
