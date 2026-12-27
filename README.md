# GeminiZero

GeminiZero removes the visible Gemini star from your own photos and videos. It runs in the browser, so your files are not uploaded.

Website: https://geminizero.haldarai.cv

## Features

- Photo cleaner: PNG, JPG and WebP input, PNG output at the same size, zip download for several photos.
- Video cleaner: MP4, MOV and WebM input, MP4 output, sound kept where it can be copied.
- Processing, success and failure animations.
- Layouts for phones, tablets and computers, with light and dark mode.
- No account and no payment.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Landing page |
| `gemini-star-remover.html` | Photo cleaner |
| `gemini-star-remover-video.html` | Video cleaner |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `logo.svg` | Logo and icons |
| `og-image.png` | Picture shown when the link is shared |
| `site.webmanifest`, `robots.txt`, `sitemap.xml` | App details and search engine files |

There is nothing to install or build.

## Run on your computer

1. Unzip the package.
2. Open a terminal in that folder and run `python3 -m http.server 8000` (on Windows, `py -m http.server 8000`).
3. Visit http://localhost:8000

## Put it online

1. Choose a static host, such as Cloudflare Pages, Netlify or GitHub Pages.
2. Upload all the files to the top level of the site, not inside another folder.
3. In the host’s settings, add the custom domain `geminizero.haldarai.cv`.
4. In the DNS settings for `haldarai.cv`, add the record the host gives you (usually a CNAME for `geminizero`).
5. Make sure the address opens with `https://`. The video cleaner does not work over plain `http://` on a public domain.
6. Add the site to Google Search Console and submit `https://geminizero.haldarai.cv/sitemap.xml`.

## How to use

1. Open the photo or video cleaner.
2. Choose your files or drop them on the box.
3. Wait for the green tick, then save. If you see a red cross but can see a star, tap the star in the picture.

## Limits

- Only the visible star is removed. The hidden SynthID mark stays.
- Video cleaning works best in Chrome on a computer. Long or large videos need more memory and time.
- Instagram’s built-in browser often cannot save files. Open the site in Chrome or Safari.
- Fonts load from Google Fonts. Your photos and videos are not sent there.

Use it on work you made yourself. If AI made it, say so when you post.

## Owner and contact

HaldarAi is an individual venture owned by Subhojit Haldar.

- Instagram: https://www.instagram.com/sourceium
- Telegram: https://t.me/sourceium

GeminiZero is not affiliated with Google. Gemini is a Google trademark.

## Credits and licences

- Removal tools shared by [@rohitkunte.ai](https://www.instagram.com/rohitkunte.ai/).
- The photo cleaner uses work from [GeminiWatermarkTool](https://github.com/allenk/GeminiWatermarkTool) (AllenK) and [gemini-watermark-remover](https://github.com/GargantuaX/gemini-watermark-remover) (Jad), under the MIT License. The full text is in the page’s source.
- The video cleaner uses [Mediabunny](https://github.com/Vanilagy/mediabunny), under the [Mozilla Public License 2.0](https://mozilla.org/MPL/2.0/).

Keep these notices when you copy or change the files. Full terms are in `LICENSE.txt`.
