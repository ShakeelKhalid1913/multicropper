# MultiCropper

A simple browser tool to crop **one image into many**. Upload a single image, split it automatically or draw your own regions, rename each crop, and download everything as a ZIP.

**Live demo:** [https://shakeelkhalid1913.github.io/multicropper/](https://shakeelkhalid1913.github.io/multicropper/)

## Features

- **Upload** one image (drag & drop or file picker)
- **Auto split** into equal parts:
  - Grid (rows × columns)
  - Horizontal strips
  - Vertical strips
- **Manual crop** — draw multiple regions on the image; move, rename, undo, or delete them
- **Fixed sample size** — set a reusable size (e.g. 220×240) or copy size from a selected crop, then click to place many crops of that size
- **Rename** each crop (defaults to `Crop 1`, `Crop 2`, …)
- **Download ZIP** with all crops as PNG, JPEG, or WebP
- Runs entirely in your browser — nothing is uploaded to a server

## Usage

1. Open the [live demo](https://shakeelkhalid1913.github.io/multicropper/) or open `index.html` locally in a browser.
2. Drop or select an image.
3. Choose **Auto split** or **Manual**.
   - In Manual, use **Free draw** or **Fixed size** (enter width/height, or select a crop and click **Use selected crop as size**).
4. Optionally rename crops in the preview cards.
5. Click **Download ZIP**.

## Local development

No build step. Open the file directly:

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

Or serve with any static server:

```bash
npx serve .
```

## Tech

- Plain HTML, CSS, and JavaScript
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [JSZip](https://stuk.github.io/jszip/) for ZIP export

## License

MIT
