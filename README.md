# Feed Me

An Obsidian plugin that downloads RSS/Atom feed articles as local markdown files.

> **Warning:** This plugin was created for personal use and is not actively maintained or supported. The bulk of the code was written by AI (Claude by Anthropic). Use at your own risk.

Forked from [Local RSS](https://github.com/onikun94/obsidian-local-rss) by onikun94.

## Key Features

- Download RSS and Atom feed articles as markdown files
- Customizable templates for article content and filenames
- Automatic periodic feed updates
- Per-feed folders and enable/disable controls
- Auto-delete old articles
- Image extraction (from feeds and OGP)
- **Download registry** — tracks all downloaded article URLs so that removed articles are not re-downloaded on subsequent updates

## Download Registry

The original Local RSS plugin determines whether to download an article by checking if a file with that title already exists in the feed folder. If you remove an article, it gets re-downloaded on the next update.

Feed Me maintains a persistent registry of all downloaded article URLs in `data.json`. Once an article has been downloaded, its URL is recorded. Even if the file is later removed from the vault, the plugin will not re-download it.

## Additional Fix

Feed Me also fixes Atom feed link extraction for Blogspot blogs. The original plugin would sometimes store comment feed URLs instead of actual article URLs. Feed Me correctly identifies the `rel="alternate"` link (the real article URL).

## Building

```bash
mise install   # Node and pnpm versions are pinned in mise.toml
pnpm install
pnpm run build
```

## Installation

Copy `main.js`, `manifest.json`, and `styles.css` to your vault's `.obsidian/plugins/feed-me/` directory.

## Credits

Based on [Local RSS](https://github.com/onikun94/obsidian-local-rss) by onikun94, licensed under ISC.
