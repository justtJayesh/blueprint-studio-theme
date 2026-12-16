<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
    <img alt="Blueprint Studio: a dark and a light theme for the Zed editor" src="assets/banner-dark.png" width="100%">
  </picture>
</p>

<p align="center">
  A dark and a light theme for <a href="https://zed.dev">Zed</a>, built around deep blue title and status bars,<br>
  soft neutral surfaces and clear, distinct syntax colors.
</p>

<p align="center">
  <a href="https://zed.dev/extensions"><img alt="Zed extension" src="https://img.shields.io/badge/Zed-extension-1348DC?style=flat-square&labelColor=101115"></a>
  <img alt="Dark and light variants" src="https://img.shields.io/badge/variants-dark%20%2B%20light-1348DC?style=flat-square&labelColor=101115">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-1348DC?style=flat-square&labelColor=101115"></a>
</p>

<br>

## Palette

| Theme | Editor | Panels | Bars |
| :-- | :-- | :-- | :-- |
| **Blueprint Studio Dark** | ![#101115](https://img.shields.io/badge/-%23101115-101115?style=flat-square) | ![#1b1c22](https://img.shields.io/badge/-%231b1c22-1b1c22?style=flat-square) | ![#1348dc](https://img.shields.io/badge/-%231348dc-1348dc?style=flat-square) |
| **Blueprint Studio Light** | ![#faf9fa](https://img.shields.io/badge/-%23faf9fa-faf9fa?style=flat-square) | ![#ebebec](https://img.shields.io/badge/-%23ebebec-ebebec?style=flat-square) | ![#1348dc](https://img.shields.io/badge/-%231348dc-1348dc?style=flat-square) |

In both themes the editor is the area that stands out from the panels, so it is always easy to see where you can type.

## Install

1. Open the command palette (<kbd>Cmd</kbd>/<kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>) and run **`zed: extensions`**.
2. Search for **Blueprint Studio** and click **Install**.
3. Run **`theme selector: toggle`** and pick **Blueprint Studio Dark** or **Blueprint Studio Light**.

### Follow your system's light or dark mode

Add this to your `settings.json`:

```json
"theme": {
  "mode": "system",
  "light": "Blueprint Studio Light",
  "dark": "Blueprint Studio Dark"
}
```

### Install from source

Clone this repository, then run **`zed: install dev extension`** in Zed and select the cloned folder.

## Known limitation

Zed themes can only set the *background* of the title bar and status bar. Their text and icons use the theme's global text colors, so in **Blueprint Studio Light** the labels on the blue bars are dark. This is tracked in [zed-industries/zed#68290](https://github.com/zed-industries/zed/issues/68290).

## Contributing

Issues and pull requests are welcome. For color changes, a before-and-after screenshot makes review much easier.

## License

[MIT](LICENSE)
