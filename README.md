# Syn: Fortnite thumbnail portfolio

One-page portfolio for Syn, a Fortnite YouTube thumbnail designer. It's live at [synstudios.shop](https://synstudios.shop) through GitHub Pages and the `CNAME` file.

It's plain HTML, CSS and JavaScript in one `index.html`, with images in `img/`. There's no build step.

## Sections

1. Intro: pfp, "Hi, I'm Syn." and a tilted showcase thumbnail that flattens as you scroll
2. Pitch line that lights up word by word as you scroll
3. Moving strip of all the thumbnails
4. Results: three case studies, each pairing a thumbnail with its analytics screenshot
5. Gallery of more thumbnails, which open full size in a lightbox
6. Contact section with a link to X

## Editing

| What | Where |
|------|-------|
| Case studies (names, views, chips) | `const cases` in the script at the bottom of `index.html` |
| Gallery thumbnails and captions | `const gal` in the same script |
| Contact link | `const CONTACT` in the same script, plus the "Book a thumbnail" link in the nav |
| Profile picture and tab icon | `img/pfp.webp`, `img/favicon.png`, `img/apple-touch-icon.png` |
| Thumbnails | `img/t*.webp` (case studies), `img/g*.webp` (gallery), `*s.webp` files are the small strip versions |

Animations are skipped for visitors whose device is set to reduce motion.
