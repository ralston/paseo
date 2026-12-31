QA screenshots for the link hover card plugin hook (`client.addLinkHoverCard`), PR #15671 on getpaseo/paseo.

Head under test: `9437aadd9` (`feat/plugin-link-hover-cards`).

- Web: Chrome for Testing 160.0.0.0 (HeadlessChrome) via agent-browser, 1280x800, Expo web dev build.
- Desktop: Electron 44.12.2 (Chrome 152.0.7977.169), macOS 27.3.1 arm64, 1280x800, dev build.
- Plugin: `plugin-examples/link-hover-card` copied out of the tree, with the app requirement relaxed from `>0.23.2` to `>=0.23.0` (the dev app reports 0.23.2).

For these captures the upstream `onImageContextMenu` dev-warning fix (one line in `react-native-enriched-markdown` `nativeProps`) was applied locally and not committed; it is not part of the PR.

| File | Shows |
| --- | --- |
| web-01-explicit-pr-link-card.png | Hover on "PR 15669": card "getpaseo/paseo #15669 / Pull request" |
| web-02-bare-url-card.png | Hover on the bare PR URL: card for #15670 |
| web-03-forge-ref-card.png | Hover on `#12`: card "getpaseo/paseo #12 / Issue" |
| web-04-pointer-inside-card-still-open.png | Pointer moved in small steps from the link into the card: card stays open |
| web-05-card-closed-after-pointer-leaves.png | Pointer moved away: card gone |
| web-06-non-github-link-tooltip.png | Non-GitHub link: plain URL tooltip, no card |
| web-07-no-card-before-400ms.png | About 100 ms after hover: no card yet |
| web-08-keyboard-focus-card.png | Keyboard Tab focus (focus ring) on "PR 15669" opens the card |
| web-10-click-closes-card.png | After clicking the link (opens GitHub in a new tab) and returning: no card |
| web-hover-card.webm / .gif | Recording: PR link card, pointer into card, away, docs tooltip, `#12` card, away |
| desktop-01-explicit-pr-link-card.png | Electron: explicit PR link card |
| desktop-02-bare-url-card.png | Electron: bare URL card |
| desktop-03-forge-ref-card.png | Electron: `#12` card |
| desktop-04-pointer-inside-card-still-open.png | Electron: pointer inside card, still open |
| desktop-05-non-github-link-tooltip.png | Electron: non-GitHub link tooltip, no card |
