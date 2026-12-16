# Blueprint Studio

A dark and a light theme for [Zed](https://zed.dev), built around deep blue title and status bars, soft neutral surfaces and clear, distinct syntax colors.

| Theme | Editor | Panels | Bars |
| --- | --- | --- | --- |
| Blueprint Studio Dark | `#101115` | `#1b1c22` | `#1348dc` |
| Blueprint Studio Light | `#faf9fa` | `#ebebec` | `#1348dc` |

The editor is always the area that stands out from the panels, so it is easy to see where you can type.

## Install

Open the Extensions page in Zed (`zed: extensions`), search for **Blueprint Studio** and click Install. Then pick a theme with `theme selector: toggle`.

To follow your system's light or dark mode, add this to your `settings.json`:

```json
"theme": {
  "mode": "system",
  "light": "Blueprint Studio Light",
  "dark": "Blueprint Studio Dark"
}
```

## Known limitation

Zed themes can only set the background of the title bar and status bar. Their text and icons use the theme's global text colors, so in **Blueprint Studio Light** the labels on the blue bars are dark. This is tracked in [zed-industries/zed#68290](https://github.com/zed-industries/zed/issues/68290).

## License

[MIT](LICENSE)
