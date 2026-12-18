# Handcrafted Fonts

Three small, hand-made display typefaces: **Matter**, **Wicker** and **Linseed**.

![Specimen](preview/specimen.png)

## Download

Grab **[Handcrafted-Fonts.zip](https://github.com/e-c-t-o/Handcrafted-Fonts/releases/latest/download/Handcrafted-Fonts.zip)** from the [latest release](https://github.com/e-c-t-o/Handcrafted-Fonts/releases/latest), or pick a single font:

- [Matter-Regular.ttf](https://github.com/e-c-t-o/Handcrafted-Fonts/releases/latest/download/Matter-Regular.ttf): chunky, blocky caps
- [Wicker-Regular.ttf](https://github.com/e-c-t-o/Handcrafted-Fonts/releases/latest/download/Wicker-Regular.ttf): thin, angular, woven-looking strokes
- [Linseed-Regular.ttf](https://github.com/e-c-t-o/Handcrafted-Fonts/releases/latest/download/Linseed-Regular.ttf): rough brush lettering

The same files are in [`fonts/`](fonts).

## Install

Open the `.ttf` file and click **Install** (Windows/macOS), or copy it into `~/.fonts` (Linux).

## Use on the web

```css
@font-face {
  font-family: "Linseed";
  src: url("fonts/Linseed-Regular.ttf") format("truetype");
}
h1 { font-family: "Linseed", sans-serif; }
```

## Notes

- Each font has 74 glyphs: A–Z, a–z, digits and basic punctuation. Intended for display sizes, not body text.
- Licensed under the [SIL Open Font License 1.1](LICENSE). Free for personal and commercial use.
