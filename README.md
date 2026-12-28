# LED badge message maker

MEERBÄR for FOSSASIA on 40C3 with love.

A single-page tool that turns text into a JSON file for the [Badge Magic](https://github.com/fossasia/badgemagic-app) app and 44 × 11 LED name badges.

- Up to 64 characters, including ä, ö, ü, ß and ẞ
- 8 speeds, 9 animations, and the Invert, Flash and Marquee effects
- Live preview, JSON download and copy

## Use it

Open https://meerbaer.github.io/led-badge-german/, or open `index.html` in a browser. There is nothing to build or install.

To host it with GitHub Pages, go to Settings > Pages, choose "Deploy from a branch", then pick `main` and `/ (root)`.

In the Badge Magic app, open your saved badges, choose import and pick the downloaded file.

## Animation names

The page uses the names from the older app version. Newer versions call `0x05` Animation, `0x06` Snowflake and `0x07` Picture. The badge only reads the number, so the result is the same. Preview timing is approximate.

## Credits

Letter shapes and preview logic are adapted from [FOSSASIA Badge Magic](https://github.com/fossasia/badgemagic-app), Apache License 2.0. They were ported from Dart to JavaScript, and ß, ẞ, €, … and German quotation marks were added.

## License

MIT, see `LICENSE`. The parts adapted from FOSSASIA Badge Magic (letter shapes and preview logic) remain under the Apache License 2.0, see `LICENSE-APACHE`.
