<h1 align="center">
  <img src="./assets/ia-search.png" alt="" width="128">
  <br>
  ia-search
</h1>

An interactive terminal browser and downloader for the **Internet Archive**. Built with `fzf` and the `ia` tool to search, play, and download media without leaving the shell.

## Features

### Interactive Menus

Use `fzf` to navigate collections and search results with pagination.

<img width="1148" height="1008" alt="window-2026-12-17_21-46-44" src="https://github.com/user-attachments/assets/856c562d-9815-4c95-889e-7aa1ef4a61d3" />

### Favorites

Save collections and search queries, including filters.

<img width="1148" height="1008" alt="window-2026-12-17_21-49-18" src="https://github.com/user-attachments/assets/6de1869a-196b-450e-8393-d2ce0fc48cdf" />

### Search Options

- **History & Examples** — The prompt displays your recent queries and useful example searches.
- **Exact Search** — Press `Ctrl+E` to search exactly what you typed, ignoring history suggestions.
- **Help Guide** — The built-in `--help` command lists all searchable fields like `mediatype` and `creator`.
- **Sub-Searching** — Narrow down large collections or results without reloading the whole list.

<img width="1148" height="1008" alt="window-2026-12-17_21-49-50" src="https://github.com/user-attachments/assets/62c0d2a8-b251-4f51-9084-141225445e50" />

### Media & Previews

- **Previews** — See an item's collections and file sizes in the side pane.
- **Subtitle Support** — Automatically finds and loads matching `.srt`, `.ass`, or `.vtt` files in `mpv`.
- **Integrated Players** — Opens video and audio in `mpv`, images in `swayimg`/`imv` or `nsxiv`/`sxiv`, PDFs, EPUBs, and CBZ comics in `zathura`, and text files in `vim`.
- **Gallery Mode** — Open all images in an item at once in your image viewer with **Open all images**.

<img width="1148" height="1008" alt="window-2026-12-17_21-51-19" src="https://github.com/user-attachments/assets/2a7aeb54-fb60-4434-b625-1fd52a5e6178" />

![Media preview 2](https://github.com/user-attachments/assets/ff38a5e0-0daa-4e1f-b74a-8db0a3d137f1)

![Media preview 3](https://github.com/user-attachments/assets/828925c1-298d-478d-b005-f7690d1aef10)

### Functional Tools

- **Pagination** — Results load in pages to keep the interface fast and responsive.
- **Caching** — Top collections are cached for seven days. Search results and collection pages stay cached until refreshed.
- **Downloads** — Pull videos with `yt-dlp` or any specific file using `curl`.
- **Customizable** — Set your default viewers, icons, page sizes, and paths in `~/.config/ia-search/config`.

## Installation

1. Install the [dependencies](#dependencies) listed below.
2. Copy the script to a directory in your `$PATH`.

   ```bash
   cp ia-search ~/.local/bin/
   ```

3. Make it executable.

   ```bash
   chmod +x ~/.local/bin/ia-search
   ```

## Usage

Run the script.

```bash
ia-search
```

Check the search syntax guide.

```bash
ia-search --help
```

### Browsing

Pick a collection from the main menu or select **Search all collections** to start a query. The search prompt saves your history so you can quickly re-run previous searches or pick from the examples.

The search query and page number appear above the results and side preview. Open an item and choose **Browse collections** to jump to one of its collections. The picker marks the primary collection.

### Favorites

Press `Ctrl+B` on a collection to favorite it. Use **Save this search** to keep the full query, including filters like `collection:magazine_rack AND language:jpn`. **Add magazine_rack to Favorites** saves the whole collection.

Open **Favorites** from the main menu. A filled star marks a saved search or collection in the results menu. To move your favorites to another device, copy `~/.config/ia-search/collections.list` (under `$XDG_CONFIG_HOME` if set).

### Keybindings

| Key | Action |
| --- | --- |
| `Enter` | Select highlighted item |
| `Esc` | Go back / exit |
| `Ctrl+E` | Submit exact typed query (search prompt only) |
| `Ctrl+B` | Toggle a collection favorite or remove an entry from the Favorites menu |

## Search Guide

Queries use the standard `field:value` syntax. Combine terms with `AND`, `OR`, or `NOT`.

### Common Fields

| Field | Description | Example |
| --- | --- | --- |
| `mediatype` | Content category | `mediatype:movies` |
| `title` | Work title | `title:"Floating weeds"` |
| `creator` | Author/Director | `creator:"yasujiro ozu"` |
| `uploader` | Account that uploaded the item | `uploader:someuser` |
| `subject` | Keywords/Themes | `subject:"japanese cinema"` |
| `collection` | Specific collection | `collection:vhsmovies` |
| `date` | Publication year | `date:[1980 TO 1989]` |
| `language` | ISO 639-2 code | `language:jpn` |
| `identifier` | Unique item ID | `identifier:openlibrary` |
| `format` | File format | `format:pdf` |

### Mediatypes

| Mediatype | Content |
| --- | --- |
| `texts` | Books/Documents |
| `audio` | Music/Podcasts |
| `movies` | Video/Films |
| `software` | Games/Apps |
| `image` | Photos/Art |
| `data` | Datasets |
| `web` | Web archives |

### Language Codes (ISO 639-2)

| Language | Code |
| --- | --- |
| English | `eng` |
| Japanese | `jpn` |
| French | `fre` |
| German | `ger` |
| Chinese | `zho` |
| Spanish | `spa` |
| Korean | `kor` |

## Examples

### Finding Movies by Director

```text
mediatype:movies AND creator:"yasujiro ozu"
mediatype:movies AND creator:"wong kar wai"
mediatype:movies AND creator:"edward yang"
```

### Finding by Title

```text
title:irezumi
title:"typhoon club"
mediatype:movies AND title:"blind beast"
```

### Finding Movies by Language

```text
mediatype:movies AND language:jpn
mediatype:movies AND language:chi
```

### Finding Japanese Magazines

```text
mediatype:texts AND language:jpn AND subject:magazine
collection:magazine_rack AND language:jpn
```

### Finding Image Galleries

```text
mediatype:image AND subject:magazine
subject:gravure AND mediatype:image
```

### Finding by Collection

```text
collection:anime_miscellaneous
collection:pub_playboy
collection:magazine_rack
```

### Finding Audio

```text
mediatype:audio AND subject:album
mediatype:audio AND language:jpn
```

### Finding Texts

```text
mediatype:texts AND subject:linux
mediatype:texts AND language:jpn
```

### Finding by Uploader

```text
uploader:someuser
```

## Dependencies

### Core

- `ia` (Internet Archive CLI) — Metadata and searching.
- `fzf` — Interactive menus and filtering.
- `jq` — JSON parsing.
- `curl` / `pv` — Downloads and progress bars, with Unicode blocks on supported versions of `pv`.
- `python3` — URL encoding.
- `flock` (util-linux) — Favorites file locking.

### Media Viewers

- `mpv` — Video and audio playback.
- `swayimg` / `imv` / `nsxiv` / `sxiv` — Image viewing (`swayimg` or `imv` on Wayland, `nsxiv` or `sxiv` on X11).
- `zathura` — PDF, EPUB, and CBZ reading. For CBZ, install the [`zathura-cb` plugin](https://pwmt.org/projects/zathura-cb/).
- `vim` — Text file viewing.
- `yt-dlp` — Video downloads.

## Configuration

On first run, `ia-search` creates `~/.config/ia-search/config` (under `$XDG_CONFIG_HOME` if set). You can change your apps, icons, paths, page sizes, and search settings there without editing the script:

```bash
VIDEO_PLAYER="mpv"
AUDIO_PLAYER="mpv"
IMAGE_VIEWER=""   # auto-detects Wayland/X11 when empty
PDF_VIEWER="zathura"
EPUB_VIEWER="zathura"
CBZ_VIEWER="zathura"
TEXT_VIEWER="vim"
VIDEO_DOWNLOADER="yt-dlp"

USE_NERD_ICONS="true"
USE_COLORS="true"

DOWNLOAD_BASE_DIR="$HOME/Downloads/ia-downloads"
CACHE_BASE_DIR="${XDG_CACHE_HOME:-$HOME/.cache}/ia-search"
CACHE_EXPIRY=$((60*60*24*7))

COLLECTIONS_PAGE_SIZE=28
SEARCH_PAGE_SIZE=28
BROWSE_PAGE_SIZE=29

SEARCH_HISTORY_LIMIT=20
SEARCH_PREVIEW_WINDOW="right:50%"
BROWSE_PREVIEW_WINDOW="right:50%"
```

You can also customize `SEARCH_EXAMPLES` in the same file.

> [!NOTE]
> The default icons require a [Nerd Font](https://www.nerdfonts.com/) to display correctly. If you see missing characters, either install a Nerd Font or set `USE_NERD_ICONS="false"`.

## Notes

- **Video loading slow?** This is normal — playback speed depends on Internet Archive's server speed, not your connection.
- Cache files live in `~/.cache/ia-search/` (or `CACHE_BASE_DIR` in your config). Use **Refresh page** in results or **Refresh cache** in the main menu to reload.
