# GestaltOS style guide

How GestaltOS looks, moves and talks. It applies to the shell, every view, every pack view, the macro map, the embedded Orchestrator (`--theme=gestalt`), the emergency dashboard, and the brand assets (logo, icons, banners, website). For what GestaltOS is and how it fits together, see [OVERVIEW.md](OVERVIEW.md).

The source of truth for values is `gestaltos/app/style/gestalt_style.tres` with its defaults in `gestaltos/app/scripts/style.gd` (read through `theme.gd` and `kit.gd`; see "Tuning by hand") and, for the embedded viewer, the gestalt branch of `orchestrator-viewer/viewer/scripts/graph_view.gd`. If this guide and the code disagree, fix one of them in the same PR.

## The one rule

**Soft colours, sharp nodes.** Areas and lines are quiet, desaturated and mostly thin. The things that matter (nodes, the live path, the one value you need) are crisp circles with a lit core. Nothing else competes with them.

Everything below follows from that:

1. Structure is carried by **lines**, not by filled shapes. No blocky fills, no solid polygons, no heavy cards.
2. **Fewer, larger nodes.** Show what someone needs to act on; group or collapse the rest.
3. **State is light, not motion.** A node lights up, dims or gets a rim. It does not shake, bounce or pulse fast.
4. **Data sits around nodes**, in small monospace labels, like annotations on a technical drawing.
5. **The background lives, the subject stays still.** The slate network drifts gently; the orange subject on top of it is static.

## Palette

Warm charcoal ground, slate blue for structure, burnt orange for what is alive. These tokens come from Hendrik's reference (charcoal ~#1e1e1c, slate ~#5a6672, burnt orange ~#8a421e, node cores ~#d2692f) as tuned in the shipped start screen.

| Token | Hex | Use it for | Do not use it for |
|---|---|---|---|
| `BG` | `#21201b` | Window background; the fill inside a down node (an empty hole) | Text |
| `PANEL` | `#29281f` | Side panels, lists, dialogs (at ~0.96 alpha) | Large blocks inside the canvas |
| `SOFT_BLUE` | `#7d93a8` | Readable light chrome: sidebar headers, secondary labels, chart lines, doc headings | Status |
| `SLATE` (`SOFT_BLUE_DIM`) | `#586673` | Background network, edges, dividers (0.25 to 0.4 alpha), the "gestalt" half of the wordmark | Status |
| `SLATE_DIM` | `#46525f` | Nodes in an unknown or idle state | Text |
| `ORANGE` | `#c0612e` | Lit nodes (up/working), selection rings, active tab underline, sparklines, flow dots on live edges, the "OS" half of the wordmark | Body text, backgrounds |
| `ORANGE_SOFT` | `#893f1a` | Unlit orange nodes, node rims (darkened 0.3 to 0.35), row highlight (0.18 alpha) | Text |
| `NODE_CORE` | `#ffd9b8` | Small bright core (35% of radius) inside the most active node only | Anything else |
| `TAN` | `#8a837b` | Small data labels around nodes, secondary values, hover rings | Titles |
| `TEXT` | `#c9ced6` | Primary text and titles | Large areas |
| `TEXT_DIM` | `#8796a6` | Section headers (uppercase), hints, empty states | Values the user must read |
| `GOOD` | `#7fa48a` | Success results, forwarded messages | "Up" on nodes (that is orange) |
| `WARN` | `#d9a441` | Slow, awaiting, quiet program, needs approval | Decoration |
| `BAD` | `#c8555d` | Down, failed, rejected; the rim of a down node | Fills of large areas |
| `LINE` | slate at 0.4 alpha | Every panel divider and rule | Node edges |
| `RAISED` | `#33322a` | Popups and menus that sit above a panel | Panels |
| `MAUVE` | `#b58aa5` | Sixth series in a multi-series chart | Anything else |

Rules:

- **Orange means alive.** If something is orange, it is up, working, selected or live. Never use orange for decoration.
- **Alpha before new colours.** Need a lighter line? Use the same token at lower alpha, or `.lightened()`/`.darkened()` by 0.1 to 0.35. Do not add a hex value.
- **New tokens go in `style.gd`** (an `@export`, then a line in `theme.gd`'s `use()`) with a one-line comment saying what they are for. No hard-coded colours in view scripts.
- Saturated hues from the classic viewer (purple tool calls, bright red, pink/cyan memory) are remapped to muted equivalents under `--theme=gestalt`. Keep that mapping when adding a new viewer colour.

## State colours

One mapping everywhere: macro map, systems list, stats panel, ticket graph, embedded Orchestrator. `Theme.status_color()` is the helper.

| State | Node | Label colour | Notes |
|---|---|---|---|
| Up / working | `ORANGE` lightened 0.08, dark orange rim | `TAN` | The most active node may get the `#ffd9b8` core |
| Idle / done | `ORANGE_SOFT` | `TAN` | Lit is reserved for activity |
| Slow / awaiting / quiet | `ORANGE_SOFT` fill + `WARN` ring (1.5 px) | `WARN` | Awaiting approval may use an orange-lightened ring instead |
| Stalled | `BAD` (`#d0545c` in the viewer) ring or flag | `BAD` | Say what stalled and for how long ("STALLED: tool call for 4m") |
| Down / failed | `BG` fill (a hole) + `BAD` ring (1.5 px) | `BAD` at 0.8 alpha | An empty circle reads as "missing" without a red blob |
| Lost / unknown | `SLATE_DIM` fill | `TEXT_DIM` | Unknown is not an error; do not paint it red |

Never show state by colour alone in a list: pair it with a word (`UP`, `DOWN`, `STALLED`) or a value (`412 ms`, `down`).

## Typography

Three faces, all system fonts so nothing ships with the app (see `Theme.mono()`, `Theme.thin()` and `Theme.sans()`):

- **Mono** (DejaVu Sans Mono, Consolas, Menlo): data labels, ids, values, section headers, the status box.
- **Sans** (Noto Sans, Inter, Segoe UI, weight 400): anything meant to be read: tabs, buttons, chips, list rows, prose, notices.
- **Thin sans** (Montserrat, Segoe UI, Helvetica Neue, weight 300): view titles, node names on the macro map, the wordmark.

The website uses the same split: Montserrat for headings, the wordmark and the tagline; Noto Sans 400 for body text; JetBrains Mono for data and labels. Never set body text in Montserrat.

| Role | Face | Size | Colour | Case |
|---|---|---|---|---|
| Wordmark `gestalt` + `OS` | Thin | 16 | `SLATE` + `ORANGE` | As written, lower `gestalt`, upper `OS` |
| View title | Thin | 18 | `TEXT` | Sentence case |
| Node name (macro map) | Thin | 15 | `TEXT` | As the pack names it |
| Big stat value | Mono | 14 | `TEXT` | |
| Stat tile value (Halo panel, routing hub) | Thin | 20 to 26 | `TEXT` | |
| Summary line under a view title | Sans | 12 | count in its state colour, zero in `SLATE` | Sentence case |
| Tabs, buttons, chips | Sans | 12 | `TEXT` / `TEXT_DIM` | Sentence case |
| List rows, body text, notices | Sans | 13 | `TEXT` / `TEXT_DIM` | Sentence case |
| Section headers, table column headers, detail sub-headings | Mono | 10 | `TEXT_DIM`, count in `TAN` | UPPERCASE |
| Meta values in rows (sizes, times, owners) | Mono | 10 to 11 | `TAN` / `TEXT_DIM` | Lowercase |
| Data labels around nodes | Mono | 10 | `TAN` at 0.9 | Lowercase keys: `d:`, `θ:`, `ms`, ids |

### Tuning by hand

The values in this guide live in two files under `gestaltos/app/style/`, so the look can be changed in the
Godot editor without touching code:

| File | Holds | Edit it in |
| --- | --- | --- |
| `gestalt_style.tres` | Colour tokens, font names and weights, header and panel sizes, padding, backdrop strength, timing | The Inspector (double-click the file in the FileSystem dock) |
| `gestalt.tres` | The look of real widgets: text boxes, dropdowns, buttons in dialogs, pop-up menus | The Theme panel |

Run the app from the project (`godot --path gestaltos/app`), change a value, save. A running app repaints
within half a second; an exported build reads the files once at start. Text sizes 10, 11, 12, 13 and 18 are the tokens
`size_xs`, `size_s`, `size_m`, `size_l` and `title_size` (`Theme_.FS_XS` to `Theme_.FS_TITLE` in code); write
the token, not the number. Row heights and baselines inside views are still fixed numbers, so a size moved by
more than a point or two will look off until that view is rebuilt on the kit. A value missing from
`gestalt_style.tres` means "the default in `scripts/style.gd`"; Godot only writes the values that differ.
`tools/make_style.gd` recreates both files from the defaults (it refuses to overwrite without `--force`).
The tables in this guide describe the defaults: when a tuned value is meant to stay, change it here too.

### The kit

Shared elements are scenes in `gestaltos/app/kit/`, built from Godot's own controls and styled by type
variations in `gestalt.tres`. Open `kit/gallery.tscn` in the editor to see and tune them side by side, or run
`godot --path gestaltos/app -- --kit`. Views are being moved onto these parts one at a time; until a view is
moved it draws the same elements itself with the `Kit.*` helpers below.

| Scene | What it is | Set on it |
| --- | --- | --- |
| `view_header` | Title, header buttons on the right, summary line | `title`, `set_summary(parts)`, `actions()` |
| `section_header` | Small capitals, count, fold mark | `label`, `count`, `foldable`, `folded` |
| `chip` | Filter toggle with a count | `label`, `count`, `button_pressed` |
| `status_badge` | State as a dot and a word | `text`, `color`, `hollow`, `set_status(Kit.status_look(..))` |
| `list_row` | Dot, priority mark, title, dim sub line, note and state word on the right; picked when pressed | `title`, `sub`, `note`, `state`, `state_color`, `dot`, `show_dot`, `hollow`, `mark`, `mark_color`, `dim` |
| `table_row` | A table row: cells from the view's columns (fixed widths, one flexible); picked when pressed | `set_cells([{text, w, flex, align, mono, color, size}])` |
| `stat_tile` | A dashboard widget: label, lane arrows, big value (`StatValueLabel`), list rows, gauge bar or trend line; outlined while editing | `label`, `value`, `kind`, `fraction`, `series`, `rows`, `lanes`, `editing`, `picked`, `value_size` |
| `initiative_row` | An initiative in Home: title, one dot per ticket (done, working, needs, stuck, draft, open), note in its state's colour | `title`, `dots`, `note`, `note_color`, `max_dots` |
| `meter` | An htop-style meter for Infrastructure: label, pipes lit in the load colour (last lit pipe red), ghost slots, detail line | `label`, `percent`, `detail`, `pipe_width`, `pipe_gap`, `pipe_height`, the load colours |
| `action_row` | Action or link in a side panel | `label`, `kind` (view, link, hazard), `external` |
| `fact_row` | Key and wrapping value | `key`, `value`, `key_width` |
| `side_panel` | Tinted right column that scrolls | `width`, `body()` |
| `list_reader` | List column, divider, reader; each side a fixed head over a part that scrolls | `list_share`, `list_min_w`, `list_max_w`, `list_head()`, `list()`, `reader_head()`, `reader()` |
| `empty_state` | One sentence and at most one button | `text`, `action` |
| `dot` | Filled dot or hollow ring, with an optional core inside | `color`, `radius`, `hollow`, `core` |

A record's content in a reader is built with `kit/doc.gd` (`KitDoc`): `fact`, `heading`, `body`, `para`,
`items`, `pills`, `link`, the same calls as the drawn `Kit.Doc`, made of the scenes above.

Views moved onto the kit are scenes in `gestaltos/app/views/` (so far: `env_view.tscn` Environment, `files_view.tscn` Files, `board_view.tscn` boards, `dashboard_view.tscn` dashboards, `home_view.tscn` Home, `infra_view.tscn` Infrastructure, `installer_view.tscn` the Installer). Open
one in the editor to change its layout; its script only fills it.

Buttons are plain `Button` nodes with a variation: `KitButton` (normal), `PrimaryButton`, `DangerButton`,
`GhostButton`, and `TextLinkButton` for a link in running text. Text uses `Label` variations: `TitleLabel`, `SummaryLabel`, `SectionLabel`, `RowLabel`,
`BodyLabel`, `KeyLabel`, `ValueLabel`, `MetaLabel`, `CountLabel`, `StateLabel`, `PillLabel`.

**One palette.** The theme file and the kit scenes are written in the default palette. When the app runs,
any colour in them that is a default palette colour is shown as the current value from
`gestalt_style.tres` (alpha kept), and the same goes for the five text sizes and the three font lists. So a
palette change reaches drawn views and widgets together. A colour picked by hand that is not a palette
colour is left alone. The editor preview always shows the default palette.

Canvases that stay drawn (graph, macro map, routing, Systems, the tab bar, the start screen, the CPU core
matrix) take every colour from `Theme_` and every text size from the five size tokens (a mark or a big
number is a token plus a step, such as `FS_L + 1`). `test_theme` fails on a colour literal or a fixed text
size in a draw call outside `theme.gd` and `style.gd`.

### Motion

Transitions are files in `gestaltos/app/style/motion/`, made with the
[Tween Suite](https://github.com/KoBeWi/Godot-Tween-Suite) add-on (MIT, in `app/addons/TweenSuite`). Double-click
one in the editor and the **Tweens** tab at the bottom shows its steps: property, duration, easing and
transition, with a play button to preview it on a node.

| File | Plays when | Default |
| --- | --- | --- |
| `view_in.tres` | You change tab | Fade from 0 to 1 over 0.14 s, cubic ease out |
| `panel_in.tres` | The side panel shows a different system or record | Fade from 0.35 to 1 over 0.16 s |

`motion` (off makes everything appear at once) and `motion_speed` (2 = twice as fast) are in
`gestalt_style.tres` under "Motion". A transition must end at the node's normal state (alpha 1, its own
position), so turning motion off never leaves anything half shown. Code plays one with
`Kit.play(node, "view_in")`; a new transition is a new file there plus one `Kit.play` call.
`tools/make_motion.gd` wrote the two defaults and only creates what is missing.

### Heading ladder

Every view reads top to bottom through the same levels, drawn by the same helpers in `kit.gd`, so no view styles a level on its own:

| Level | Helper | Look | Where |
|---|---|---|---|
| 1. View title | `Kit.title()` | Thin 18 `TEXT` on the 36 px baseline, x `PAD` | Every view, top left. Canvas views (Routing, Graph, Systems, Halo) too |
| 2. Summary line | `Kit.summary()` | Sans 12 on the 68 px baseline (`SUMMARY_Y`): counts first, each in its state colour, a zero in `SLATE`; or one dim sentence | Under every view title. "All 13 systems up." when nothing needs attention |
| 3. Section header | `Kit.section()` | Mono 10 caps `TEXT_DIM`, count in `TAN`, `▾`/`▸` when it folds | Groups in every list and side panel: needs you, stuck, project, service group, MCP servers |
| 4. Row | (view) | Sans 13 `TEXT`, meta in mono 10 to 11 `TAN`; picked row via `Kit.selected_row()` (2 px orange bar, orange tint 0.07) | Every list |
| 5. Detail title | `Kit.detail_title()` or the reader's own | Thin 18 `TEXT` on the 36 px baseline, id or path under it in mono 10 `TEXT_DIM` | The reader or side panel for a picked record |
| 6. Detail sub-heading | `Doc.heading()` | Same as a section header | Goal, Done when, Steps, What it is. Markdown `##` and lower map here; a document's `#` title is sans 15 |

Content starts at `Kit.CONTENT_Y` (84 px): search boxes, filters and lists sit there, under the summary line. Facts (key and value) keep sans 12 `SOFT_BLUE` keys (`Doc.fact()`); dense machine facts (uptime, swap) may use mono 10 `TAN` keys. Orange never colours a heading: only the counts in a summary line carry state colour.

No bold. Emphasis comes from colour (`TEXT` vs `TAN`) or an orange underline, not weight. Numbers go through `Theme.fmt()` so whole numbers never show `.0`.

## Spacing and layout

- Base unit is 4 px; common steps are 8, 12, 16, 20 and 24. The canvas margin is 16 to 20 px.
- Tab bar is 38 px high with a 1 px divider under it. Buttons and filter rows are 28 px (`Kit.BTN_H`).
- Panels are separated by a single full-height 1 px `LINE`, not by boxes, shadows or borders on all sides.
- **Shared view chrome** (`kit.gd`: `PAD`, `TOP_H`, `TITLE_Y`, `Kit.title()`). Home and Infrastructure are the reference:
  - Side padding is 20 px (`PAD`). The header band is 58 px (`TOP_H`).
  - A panel or detail title is thin 18 `TEXT` on the 36 px baseline (`Kit.title()`). Header buttons sit on the same band at y 16, right aligned 20 px from the panel edge, built with `Kit.button()`.
  - Three-column views use a 320 px left panel and a 360 px right panel (right panel filled `PANEL` at 0.6). List-and-reader views (boards, Environment, Files) give the list 38 to 42% of the width.
  - The ticket board leads with its three counts in its summary line, right under the title (UI.md, "lead with counts"). Click a count to show only that section.
  - Three-column views (Home, Infrastructure, Systems) use 320 px left and 360 px right. List-and-reader views take the list width from `Kit.list_w()` (40%, 360 to 560 px).
  - Actions and links in a side panel are rows (`Kit.action_row()`: dot, label, chevron), not a stack of full-width boxes. Dot colour says what the row does: orange opens a view, tan a link, soft blue a command, a red ring a hazard. Buttons that sit in a header or beside a record (`Kit.button()`) take their natural width.
  - A list row that is down gets a 2 px red marker at its left edge and a hole-with-red-rim status mark. Never a red-filled row.
  - Every view sits on the same background: add `Backdrop` (`scripts/backdrop.gd`) as the view's first child and do not fill `BG` yourself. It runs the network at one strength (0.2) everywhere. Graph labels get a `BG` plate so edges never cross text.
- The canvas is the hero. Side panels (stats, details) take the right edge and can be closed; the canvas never shrinks below half the window.
- Text in panels is left aligned; values in lists are right aligned in mono so digits line up.
- Scale with the window: sizes are given at 1080p and scaled by the window height, as the start screen does.

## Nodes

- **Shape:** a circle. Always. Draw a rim first (radius + 1.2 to 1.5, `ORANGE_SOFT` darkened 0.3 to 0.35, ~0.9 alpha), then the fill. Use antialiasing.
- **Size:** macro map radius 9 at 1080p; ticket graph 7.5 (6 when compact); start screen nodes vary with the traced shape. When in doubt, go larger and show fewer. A node smaller than 5 px is a dot in the background, not a node.
- **Count:** if a view would show more than about 40 subject nodes, group them (by status, owner or session) and let the user drill in.
- **Selection:** a thin `TAN` ring at radius + 6 to 7 (1 px, 0.7 alpha). Focus or "you are here": an `ORANGE` ring at radius + 12 (1.5 px).
- **Labels:** name above or to the right in `TEXT`; extra data below or trailing in `TAN` mono 10, joined with ` · `, clipped with an ellipsis to the space available. Never let labels overlap a node.
- **Vector arrows:** short thin arrows (1 px, 6 px head at ±0.45 rad) from a node's edge show direction or flow. Use sparingly.

## Edges and the background network

- Edges are 1 px, antialiased. Idle edges `SLATE` at 0.25; live edges `ORANGE` lightened 0.2 at 0.45, with small flow dots (radius 2, 0.8 alpha) travelling along them.
- **Strong and weak lines:** in traced shapes (the rabbit) weak lines are 0.8 px, strong lines 1.3 px, and there are slightly more thin lines than thick ones. Weak lines sit at 0.12 to 0.45 alpha, strong at 0.15 to 0.75, rising as the shape lights up.
- **Background network:** about 110 slate dots (radius 2.4 to 2.6, 0.85 to 0.9 alpha) linked when closer than ~130 px at 1080p, line alpha fading with distance. It drifts slowly. Optional tiny mono labels (`SLATE` 0.6, size 10) on a few dots. Behind other views it runs at reduced strength so it never fights the subject.

## Rings and the dot grid (embedded Orchestrator)

These are the viewer's effects and keep their behaviour inside GestaltOS:

- **Dot grid:** default spacing one third of the original (`--grid` overrides). Dots are faint `SLATE`.
- **Context rings:** brightness raised 25% from the original, concentrated at the centre, fading out within about one node diameter. They are light around a node, not a filled halo.
- Under `--theme=gestalt` the viewer's colours map to the tokens above (orchestrator = `ORANGE`, stalled = `#d0545c`, lost = `TAN`, unknown = `SLATE_DIM`).

## Motion

- The background drifts; subjects do not. Transitions (lighting up, dimming) ease over 0.2 to 0.6 s.
- Flow dots on live edges are the only continuous motion on the subject layer.
- No blinking. A stalled node is shown by its ring and label, not a flashing alarm.
- The start screen stays up until the user clicks or presses a key. Never auto-dismiss it.

## The start screen

The reference composition for the whole suite:

- A static burnt-orange **rabbit** traced from the reference image (detected circles and measured lines, never hand placed), with strong and weak lines and slightly more thin than thick.
- It sits **on top of** the drifting slate network, which fills the window.
- Small mono **data labels** around the rabbit's nodes (ids, coordinates, `d:` and `θ:` values) and short vector arrows from its extremities.
- A small top-left **status box** (`STATUS`, `SYSTEMS`, `FPS`) in mono.
- The rabbit lights up as systems come up: state as light, not motion.
- Brand line: `gestaltOS - Lean agentic systems`.

Screenshots for reference live in the project files under `gestaltos/` (`start-screen.png`, `macro-map.png`, `tabs-orchestrator.png`, `phase3-ticket-graph.png`, `halo-dashboard.png`).

## Brand: logo, icons and banners

Files, sources and the generator live in [`gestaltos/brand/`](../brand/README.md). Use those files; do not redraw the mark.

**The mark** is the traced rabbit from the start screen (same `NODES`/`STRONG`/`WEAK` data as `splash.gd` and `website/index.html`), over a few slate nodes. It is never rotated, recoloured, stretched or given a new pose.

**The wordmark** is `gestalt` in `SLATE` plus `OS` in `ORANGE`, Montserrat thin (200 for large sizes, 300 at small sizes, 400 below 64 px), with `OS` 10% larger than `gestalt`. One word, no space. In running text write "GestaltOS"; the lower-case `gestaltOS` is only for the drawn wordmark. The short form is **gOS** (`g` slate, `OS` orange), used for badges and small icons.

**Taglines**, always in this order and style:

- `LEAN AGENTIC SYSTEMS`: Montserrat 300, uppercase, wide tracking (about 0.4 em), light tan `#b1aaa0`.
- `QUALITY · EFFICIENCY · CONTROL`: mono, uppercase, tracked about 0.2 em, pale orange `#d49168`, joined with middle dots.

**Which file where:**

| Need | File |
|---|---|
| App icon, avatar (128 px and up) | `icon-rabbit` (rounded), `-circle`, `-square` |
| Favicon, tray, anything 16 to 64 px | `icon-small` or `icon-gos-small` (heavier lines, fewer nodes) |
| Badge with the short name | `icon-gos` |
| Wordmark on its own | `logo-gos`, `logo-gos-transparent` |
| Rabbit placed on another surface | `mark-rabbit-only-transparent` (works on dark and light) or `mark-rabbit-transparent` (with nodes) |
| Tool that mishandles opacity | `mark-rabbit-flat`, `mark-rabbit-only-flat` (colours pre-blended onto `BG`; dark surfaces only) |
| GitHub social preview, README header | `banner-split` or `banner-stacked` (1280x640) |
| Wide social header | `banner-wide` (1500x500) |

**Rules:**

- Background is always `BG` `#21201b`, the app's own background, or transparent. No other fills, no gradients, no light backgrounds behind the full-colour icons.
- Clear space around the mark and wordmark is at least the height of the `O`. Keep labels and the network's data text out of that space.
- Below 64 px use the `-small` files. The full rabbit turns into a blob at small sizes.
- Data labels (`d:1.4pt`, `θ:12°`) belong on large uses only (banners, the detail icon), never on icons.
- Text in the SVGs is outlined. To change wording, edit `tools/gen_brand.py` and regenerate; do not edit paths by hand.

## Copy and wording

Tone: calm, plain, specific. Say what is true and what the user can do next. No exclamation marks, no jokes, no "Oops".

- **Sentence case** for titles, tabs, buttons, chips and messages. UPPERCASE only for mono section headers and status words.
- **Each view uses its own nouns.** The ticket board says "ticket", Halo says what Halo calls its things, the Orchestrator says "session" and "sub-agent", the macro map says "system". Do not borrow another view's noun, and do not say "item" or "entity". Templated messages take the noun as a parameter (`"No %ss yet."`).
- **Buttons are verbs** that name the result: "Restart", "Create", "Enable actions for Halo". Not "OK" or "Submit". "Cancel" is fine.
- **Name the thing and the number.** "Not answering at 127.0.0.1:9000." beats "Connection error". "Stalled: tool call for 4m" beats "Warning".
- **Say what an action does before it runs**, especially one that runs commands: "Off. These run commands on this computer: …". Every action asks for confirmation.
- **Dry runs say so first**: "Dry run: nothing has been changed on this computer."
- Use "this computer" for the user's machine, not "host" or "localhost", in user-facing text.
- Times are relative and short (`4m`, `2h`), sizes in GB with one decimal.
- Use the middle dot ` · ` to join data on one line. Use `…` (one character) for loading and truncation.

## Empty, loading and down states

Every view handles all three; none of them show a blank canvas.

| State | What to show | Example |
|---|---|---|
| Empty (nothing yet) | One `TEXT_DIM` line, centred in the canvas, saying what will appear and, if useful, how to make it | "No tickets yet." |
| Empty (filtered) | Say the filter caused it and how to undo it | "No tickets match these filters. Try STATUS: ALL." |
| Nothing selected | Point at the next step | "Pick a ticket to read it here." |
| Loading | A single short line with `…`; keep the last good data on screen if there is any | "Loading detail…" |
| Down | The node as a `BG` hole with a `BAD` ring. In a view: one `WARN` sans 13 line from `Kit.down_text()`, naming the system, where it should answer if known, and the way back | "Ticket engine is not answering. Start it from Systems: pick it, then Actions." |
| Missing prerequisite | Say what is missing and that steps cannot run yet | "Podman is missing, so the steps below cannot run yet." |
| Feature off | Say it is off and why it is off by default | "Off. These run commands on this computer: …" |

Keep the background network running behind empty and down states so the app never looks frozen.

## Do and don't

| Do | Don't |
|---|---|
| A few large circular nodes with a rim and lit core | Dozens of tiny dots that all look alike |
| Thin slate lines carrying the structure | Filled boxes, solid polygons, gradient cards |
| Orange only for what is alive or selected | Orange headings, orange decoration |
| A down node as an empty hole with a red rim | A big red filled circle or a red background |
| Mono labels around the node (`ticket-42 · P1 · 3m`) | A tooltip or panel for data that fits beside the node |
| Static subject over a gently drifting network | A jittering or pulsing subject |
| `"No sessions match these filters. Try STATUS: ALL."` | `"No results."` |
| `"Restart Halo"` with a confirm step | `"OK"`, or running a command on first click |
| Tokens from `theme.gd` with alpha | New hex values in a view script |
| Tracing a reference image from its pixels | Eyeballing or hand-placing shapes |

## Checklist for a new view or pack view

1. Colours come only from `theme.gd` tokens (plus alpha or light/dark tweaks).
2. Nodes are circles with a rim, at least radius 6, grouped beyond about 40.
3. States use the mapping above and pair colour with a word or value.
4. Mono for data, thin sans for titles, sentence case, view's own nouns.
5. Title, summary line, section headers and picked rows come from the heading ladder helpers, never hand-drawn.
6. Empty, filtered-empty, loading and down states are all written.
7. Any action that runs a command is off by default and confirms each run.
8. Screenshot it next to the start screen; if it looks louder, take something out.
