# acres-tui

A terminal explorer for the [Art Institute of Chicago's collection](https://api.artic.edu/docs/): search it live, browse the results beside each artwork drawn in color, read its wall label, filter, sort, save favorites with notes, and zoom and pan into the art.
It is the interactive equivalent of `acres-cli`.

## Getting started

```sh
acres-tui
```

To get going: type `/`, a search such as `monet` and `enter`; move with `j` and `k`; press `enter` to fetch the full image; and `z` to see it full screen. `?` lists every key.

It opens on Highlights, a short built-in list of public-domain works (the Great Wave, a few Monets, La Grande Jatte and others).
Set `highlights` in your config to a list of artwork ids to start on your own picks instead.
Pass `--offline` to answer only from the cache, or `--from-file` to browse a file of search results from the CLI (`-` reads stdin):

```sh
acres-cli artworks > artworks.json
acres-tui --from-file artworks.json
acres-tui --offline --from-file saved.json  # your saved artworks, without the network
```

## The explorer

The TUI opens on an explorer: a search bar along the top, then the results, the art and the artwork's record side by side, and a status bar along the bottom.
Each pane is numbered in its top border, and `1` to `4` (or `tab` and `shift-tab`) move focus between them.
Hit `?` for every key, listed for the focused pane first, and `esc` to close it.

- `j` and `k` (or the arrows) move through the results, and the art and record follow, a moment after the cursor stops. `n` and `p` do the same from any pane. While you browse, the art shows only images already on disk from an earlier fetch, so browsing downloads nothing. Each row starts with a dim `•` when its image is on disk and `◦` when it needs a fetch, and `enter` or `space` fetches it.
- The record pane reads like a museum wall label: artist, title and date, medium, credit line and reference number. With it focused (`4`), `d` expands it to the full record, with dimensions, place, department, where it hangs and the description, and `enter` opens the full record in a large overlay. `o` opens the artwork on artic.edu and `y` copies its link.
- `/` opens the search bar, and `enter` searches the collection for what you typed (an empty search goes back to Highlights). More results load as you near the end of the list. With `--from-file`, the search narrows the list to titles containing what you typed instead. `up` and `down` recall earlier searches.
- `f` opens the filters: image, public domain, on view, department, artwork type and a range of years. `h`/`l` change a row, digits type a year, `enter` applies and `esc` cancels. Filters work without any search text too, to browse the whole collection. `s` cycles the sort: relevance, oldest, newest and title. Sorted, a search keeps only artworks whose title or artist has every word you typed.
- `A` lists more by the selected artwork's artist and `D` more from its department, keeping your filters and sort. `R` shows a surprise: a random artwork from the first 1,000 that match your search and filters (with `--from-file`, a random row). `backspace` goes back to the list before, with the cursor where you left it.
- `m` saves the selected artwork, or unsaves it, and saved ones are marked `*` in the results. `'` switches to the saved list and back, and `e` writes a one-line note on a saved artwork, shown under its wall label. The list is kept in `saved.json` in the data directory (`acres-tui --version` prints it) with each record whole, so it opens offline, and `--from-file saved.json` opens it too.
- `b` cycles the art from half blocks to quadrant blocks to ASCII, and `r` picks a different ramp, the characters ASCII mode draws with.
- `z` shows the art alone, full screen, until `esc` or `z` again.
- With the art focused, or in zen, `+` and `-` zoom (scrolling over the art zooms about the pointer), `h j k l` or the arrows pan by a cell (shifted, by a tenth of the view, and dragging pans too), `F` fills the frame with no letterbox and `0` fits the whole image again. Up close the 843-pixel image turns into even blocks of color. A minimap shows where you are while you move. `S` picks the frame the art is drawn on: the pane, the whole screen, a 20 x 12 Stamp, a 60 x 20 Postcard or any size up to the terminal's. `v` saves the view under a name (saving the artwork too), `V` lists the saved views to show, rename (`e`) or delete (`x`), and `X` exports the art as an `.ans` file you can `cat` (plus `.txt` in ASCII mode) to `exports/` in the data directory.
- `t` slides out a HUD over the right of the art with how long each fetch, decode, render and frame took. The log is `acres-tui.log` in the data directory (`acres-tui --version` prints where that is). It is kept across runs, and `ACRES_TUI_LOGLEVEL=debug` adds each request's outcome.
- The mouse works too: scroll the list or the record, click a row to select it, and click a pane to focus it. Set `mouse: false` in the config to keep your terminal's own text selection.

The status bar counts the results, says when the rate limit is holding a search up, shows a few useful keys for the focused pane and echoes the last key you pressed with what it did, or `not mapped here` when it did nothing there (`show_keys: false` turns that off). When something you asked for fails, such as fetching the full image, it says so in red with a hint on what to do next, until your next key. In zen it pops up over the bottom of the art instead, and `!` shows the last failure again.
Keys are set per pane, and your own config can override any of them (see [Configuration](#configuration)).

When you're done, hit `q`, then `q` or `enter` again to confirm (`esc` stays). `ctrl-c` quits without asking.

<img src="https://vhs.charm.sh/vhs-4Cpkx19weSpZ74yMODIyfs.gif" alt="Made with VHS">
<a href="https://vhs.charm.sh">
  <img src="https://stuff.charm.sh/vhs/badge.svg">
</a>

## Configuration

The built-in keys and settings are in [`.config/config.json5`](https://github.com/dylan-stark/acres/blob/main/acres-tui/.config/config.json5).
Override any of them in your own `config.json5` in the config directory, which `acres-tui --version` prints.
The [workspace README](https://github.com/dylan-stark/acres/blob/main/README.md#configuration) covers the configuration, where files live and troubleshooting.

## License

Licensed under either of [Apache License, Version 2.0](../LICENSE-APACHE) or [MIT license](../LICENSE-MIT) at your option.
