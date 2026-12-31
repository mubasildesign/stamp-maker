# Stamp maker

Turn your photos into postage stamps and collect them in an album of places.

![Stamp maker](cover.jpg)

**Free. No AI. No sign up. Runs in the browser.**

Try it: https://stamp-maker.mubasil.me

## Why it exists

Travel photos usually get lost in the camera roll. This turns each one into a small postage stamp with its place, date and story, and keeps them together in an album you can play or share.

## How it helps

| When you are | It helps you |
| --- | --- |
| Remembering trips | Collect the places you visit, one stamp each |
| Sharing a story | Play the album as a slideshow, or save one tall picture for Instagram or WhatsApp |
| Making things | Use a stamp in a card, a poster, a sticker or a journal page |
| Invitations and gifts | Put your stamp on an envelope with a postmark |

## How to use it

1. Drop in a photo, or press **Photo**.
2. Drag to move the photo, and use the slider to zoom.
3. Pick a printing style, then change the ink, shape and text. You can also click the words on the stamp.
4. Press **Place** to add the place, the date and what happened there.
5. Press **Save to album**.
6. Open **Album** and name it. Tap a stamp to edit it.
7. Press **Play story**, or **Export** the album.

## What is inside

| Part | What it does |
| --- | --- |
| Printing styles | Photo, Engraved, Two inks and Faded |
| Shapes | Upright, wide and square |
| Envelope | See the stamp on a finished envelope |
| Album | Stamps grouped by month, with places, dates and stories |
| Many photos at once | Each photo becomes its own stamp, with the date read from the photo when it has one |
| Export | One stamp or envelope as PNG, or the album as a PDF or a 1080 × 1920 picture |

## Shortcuts

| Key | Action |
| --- | --- |
| Ctrl/Cmd + E | Open Export |

## Your files and privacy

- Nothing you add is uploaded.
- The album is saved in your own browser, on that device. Clearing the browser data removes it, so export the album as a PDF to keep a copy.
- The fonts load from Google Fonts.

## Good to know

- Photos sent through chat apps often lose their date. You can type it in.
- The tall story picture shows the latest six stamps.

## How it works

The perforated edge, the engraved lines and the postmark are all drawn on a canvas from your photo. The date comes from the information the camera stores inside the picture.

The whole tool is one file, `index.html`, written in plain HTML, CSS and JavaScript. There is nothing to install or build.

## Run it on your computer

Open `index.html` in a browser.

## Put it online

1. Push these files to a Git repo, with `index.html` at the top.
2. In Cloudflare, open Workers & Pages and create a **Pages** project from the repo.
3. Leave the build command empty and set the output folder to `/`.
4. In the project's Custom domains, add `stamp-maker.mubasil.me`. If your DNS is somewhere else, also add a CNAME record there named `stamp-maker`, pointing to the `pages.dev` address.

For a different address, replace `stamp-maker.mubasil.me` in `index.html` and in this file.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole tool |
| `cover.jpg` | The picture shown when the link is shared |
| `icon.svg`, `icon.png` | The icon |
| `THIRD-PARTY.txt` | Licence of the icons used inside |

Made by [Mubasil](https://mubasil.me).
