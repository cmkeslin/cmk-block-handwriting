# CMK Block Handwriting

A free handwriting font made from Chris Keslin's own block handwriting. Most letters come in two to five hand-drawn versions, and the font switches between them automatically so repeated letters don't look stamped.

**Public domain (CC0 1.0).** Anyone may use, copy, change, rename, share and sell it, with no permission or credit needed. See [LICENSE](LICENSE).

![Sample](sample.png)

## Download

- **Desktop font (Windows / Mac):** [`fonts/ttf/CMKBlockHandwriting.ttf`](fonts/ttf/CMKBlockHandwriting.ttf). You can also download the zip from [Releases](../../releases).
- **Web fonts:** [`fonts/web/`](fonts/web/)
- **Try it:** download [`demo/index.html`](demo/index.html) and open it in a browser. The font is built in, so it works on its own.

## Use it on a web page or in HTML email (hosted on jsDelivr)

You don't need to host any files. Add this to the page's `<head>`:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/cmkeslin/cmk-block-handwriting@v4.3/cdn/cmk-block-handwriting.css">
```

Then mark any text that should be handwritten:

```html
<p class="cmk-hand">Thank you for all you do!</p>
```

You can also use the font files directly:

```css
@font-face {
  font-family: "CMK Block Handwriting";
  src: url("https://cdn.jsdelivr.net/gh/cmkeslin/cmk-block-handwriting@v4.3/fonts/web/CMKBlockHandwriting.woff2") format("woff2"),
       url("https://cdn.jsdelivr.net/gh/cmkeslin/cmk-block-handwriting@v4.3/fonts/web/CMKBlockHandwriting.woff") format("woff");
  font-display: swap;
}
.cmk-hand {
  font-family: "CMK Block Handwriting", "Segoe Print", "Bradley Hand", cursive;
  font-feature-settings: "calt" 1;
}
```

`@v4.3` pins this exact version. Use `@latest` to always get the newest release.

**Email:** a recipient sees the handwriting only if their email app loads web fonts. Apple Mail on Mac and iPhone does. Outlook for Windows and Gmail do not, and they show the fallback font instead. For a handwritten look in every inbox, send the handwriting as an image or a PDF.

## Install it on a computer

**Windows:** right-click `CMKBlockHandwriting.ttf`, choose **Install for all users**, then restart your apps. Quit OneNote completely, including from the system tray.

**Mac:** double-click `CMKBlockHandwriting.ttf`, then click **Install Font**.

**In Word:** to get the font's built-in spacing between letter pairs, open Font (Ctrl+D), go to Advanced, and tick **Kerning for fonts**. Also tick **Use Contextual Alternates** so letters vary.

## What's included

All the letters, numbers and punctuation on a standard US keyboard, plus curly quotes, dashes, the ellipsis, the bullet and the degree sign. Accented letters are not included.

## Licence

CMK Block Handwriting by Chris Keslin is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). No rights reserved. The name is not reserved, and embedding in documents is unrestricted. The full legal text is in [LICENSE](LICENSE).
