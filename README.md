# Calligraphy Studio

A free, browser-based tool for making printable calligraphy and penmanship practice sheets with guide lines. Pick a script, type your text, adjust the guides, and save the result as a PDF.

**Live app:** https://sketchardo.github.io/Calligraphy-app/

## Features

- **About 85 fonts** in five groups: copperplate and formal scripts, brush and modern calligraphy, blackletter and uncial, everyday handwriting, and a Bulgarian / Cyrillic group
- **Automatic font list:** type in Bulgarian (Cyrillic) and only Bulgarian typefaces are offered; type in English and only English typefaces are offered
- **Your own fonts:** load a `.ttf`, `.otf` or `.woff` file
- **Letter spacing:** a slider (in mm) to tighten or loosen the space between letters; double-click any slider to reset it to its default
- **Exact wrapping:** text fills each row right up to the margin and continues on the next row; untick the option to wrap by whole words instead
- **Guide lines:** baseline, waistline, ascender and descender lines, and slanted guides with adjustable angle and spacing
- **Practice rows:** choose how many solid model rows, faded tracing rows and empty rows to get for each line of text
- **Page options:** A4, US Letter or A5, portrait or landscape, adjustable margins, a title, and name and date lines
- **Colours:** change the guide line and ink colours
- **Output:** download a multi-page PDF or print directly from the browser

## How to use

1. Type the words or letters you want to practise, one line of text per exercise line.
2. Choose a script or font.
3. Set the x-height, ascender and descender sizes, and the slant angle to match your nib or pen.
4. Choose how many model, tracing and empty rows you want.
5. Click **Download PDF** or **Print**.

## Tips

- **Letter size** is set in pt or mm. Untick **Auto-fit size to x-height** to type your own size.
- For Bulgarian, choose a font from the Cyrillic group. The **Insert Bulgarian alphabet** button adds the full alphabet.
- Set the slant angle to **0** to turn off the slanted guides.
- An internet connection is needed the first time so the fonts can load.

## Run it yourself

The whole app is one file, `index.html`. Download it and open it in any modern browser. No installation or build step is needed.

## Credits

- Fonts are provided by [Google Fonts](https://fonts.google.com) under their open licences.
- PDF creation uses [jsPDF](https://github.com/parallax/jsPDF).
