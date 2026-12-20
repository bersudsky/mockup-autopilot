# Figma mockup plugin — mechanics for Claude

Request protocol **v1**. This file is the only detailed description of the
mechanics: the skill loads it on every run. When the mechanics change, this file
changes; the skill stays as it is.

## How it works

Mockups are drawn by the mockup plugin in the user's Figma (its name is in
`manifest.plugin` or in the skill). Claude does not launch it and renders
nothing itself: it reads the file through Figma MCP (`use_figma`), writes a
**request** into the file, and the open plugin polls the file every 1.5 s, picks
the request up and runs it with the same renderer as its Insert button.

Load the `figma-use` skill before every `use_figma` call.

All communication goes through shared plugin data, namespace `mockupautopilot`.
Values are JSON strings. Plain `setPluginData` does not work in `use_figma` —
use `setSharedPluginData` / `getSharedPluginData`.

| Node | Key | Written by | What |
|---|---|---|---|
| `figma.root` | `manifest` | plugin | what the plugin can do right now |
| `figma.root` | `request` | Claude | the request |
| `figma.root` | `status` | plugin | progress and result |
| mockup group | `params` | plugin | what the mockup is made of |

Each mockup is a **group** (not a frame) with the phone, covers, shadows, glass
and cards inside.

## manifest — what the plugin can do

**Never take angles, devices or colours from memory or from this file** — only
from the manifest. The set grows: new angles and colour schemes appear, and the
manifest learns about them by itself.

```json
{"v":1, "plugin":"<plugin name>", "mockupHeight":1080,
 "templates":[
   {"id":"iphone-right", "device":"iphone", "angle":"right", "name":"Right",
    "frame":[402,876], "colors":["<colour 1>","<colour 2>"], "hint":"…"}
 ]}
```

- `v` — the plugin's protocol version. If it is higher than the one at the top
  of this file, the plugin is newer than this description: follow this file but
  tell the user.
- `templates` — in the order of the plugin panel. The first template of a device
  is its default angle.
- `device`, `angle` — how to name them in a request. `name` — the panel label.
- `hint` — optional: how people call the angle. Match the user's words
  ("front", "from the top", "three quarters left") against `angle`, `name` and
  `hint`. Not sure which template is meant — ask, listing the options by `name`.
- `frame` — the design size in pt that the device screen is made for (for the
  first colour). It also tells the device of a frame: ≈402×876 is iPhone,
  ≈360×776–780 is Android.
- `frames` — optional: `{"<colour>": [w, h]}` for colours whose screen differs
  slightly (rendered with another camera). The plugin fits to these by itself.
- `colors` — colours of **this** template. The first one is the default. Sets
  may differ between templates: check the colour for each one.
- `mockupHeight` — height of the tallest finished mockup in pt. Width depends on the
  angle (currently 0.4–0.5 of the height), so leave rows to the `layout` grid:
  it steps by each mockup's actual width.

An empty manifest means the plugin has never been opened in this file.

## request

```json
{"v":1, "id":"req-1790000000000",
 "layout":{"x":0, "y":1100, "cols":4, "gap":100},
 "items":[
   {"source":"10:62", "template":"iphone-right", "color":"<colour>", "name":"Home — Right"},
   {"source":"10:26", "device":"android", "angle":"front"},
   {"source":"10:94", "template":"iphone-front",
    "highlights":[{"node":"10:120"}, {"node":"10:131"}], "glass":true},
   {"replace":"12:5", "color":"<another colour>"},
   {"source":"10:94", "template":"iphone-front", "x":3000, "y":0, "parent":"10:1"}
 ]}
```

- `id` — new and unique for every request, e.g. `"req-" + Date.now()`. A request
  whose `id` was already done is not run again.
- One item = one mockup. Item order = grid order.
- `source` — id of the frame with the design. Exported at 4×.
- `template` — id from the manifest, or `device` + `angle`. Nothing given — the
  first template in the manifest.
- `color` — a name from the template's `colors`; case and spaces do not matter.
  Not given — the default one. A colour the template does not have is an item
  error.
- `name` — name of the mockup group. Default: "<frame name> — <template name>".
- `replace` — redraw an existing mockup in place: same parent, layer order and
  position. Whatever is not given comes from its `params` (source, template,
  colour, highlights, glass, cover). A new screen in an old mockup is
  `replace` + `source`; its old highlights are then dropped.
- `x`, `y` — mockup position in the parent's coordinates; `parent` — id of a
  section or frame. Without `x`/`y` — the `layout` grid; without `parent` — the
  page of the source frame.
- `layout`: `x`, `y` — top-left corner of the grid. Without them the grid starts
  400 pt to the right of all source frames, aligned to their top. `cols` — per
  row (4), `gap` — spacing (100).
- `fit` — `false` turns off height fitting for this item (see below).
- `swappable` — `true` keeps the screen as its own layer instead of baking the
  design into the mockup picture (see below). Default `false`; on `replace` it
  stays as it was in the old mockup.

### Highlights

A highlight lifts part of the screen out of the phone as a floating card, with a
shadow, optionally frosted glass under it and optionally a cover patch over the
place it came from.

- `highlights` — up to **4** per mockup. Each is either `{"node":"<layer id>"}` —
  a layer **inside the source frame** (preferred) — or `{"x", "y", "w", "h"}` in pt
  of the frame. Optional per highlight: `r` — corner radius in pt (by default the
  layer's own radius; a layer without one, such as a row or a square block
  inside a card, takes it from the rounded card around it — near a corner the
  card's radius minus the inset from that corner, in the middle of the card the
  card's radius minus the side inset, or the card's own radius if that inset is
  as large; a card never comes out square; only if there is no rounded card
  around, the device's usual one). Leave `r` out unless the user asks for a
  specific radius. `dy` — vertical offset
  of the card in pt, as in the plugin's area picker.
- **Leave `dy` out by default.** A card grows around its centre and can cover the
  title of its own section; without `dy` the plugin notices this and places the
  card 8 pt under the title, never lower than the element itself (nothing moves
  if the title is inside the highlight). Set `dy` only when the user asks for a specific offset; `"dy":0`
  means "don't move at all".
- Every highlight is its own card, enlarged around its own centre. Areas that
  touch inside the same block (rows of one card, gap up to 24 pt) merge into one
  area, so two rows of a grid come out as one card. A card that would overlap the
  card above it moves down under it automatically.
- `glass` — frosted glass under the cards (default `false`).
- `cover` — paint over the place the card came from. An independent switch:
  it works with or without glass. If you leave it out, it follows `glass`
  (glass blurs the element left on the screen, so glass turns the cover on);
  on `replace` it stays as it was in the old mockup unless `glass: true` is
  given. Set `"cover": false` with glass, or `"cover": true` without it, only
  when the user asks.
- On `replace` without `highlights` the old ones are kept (same screen only).
  `"highlights": []` removes them.

**Finding the layer.** People point at an element in one of three ways — all
must work:

1. **Words** ("the balance card", "the Buy button"): search the frame's layers
   by name and by the text inside them (TEXT nodes).
2. **A screenshot of the element in the chat:** look at it, take a screenshot of
   the frame (`get_screenshot` or `node.screenshot()`), list the frame's layers
   with their boxes and texts, and match by text and look. Prefer the smallest
   layer that has its own background and fully contains the element.
3. **A selection in Figma** ("this one" with a layer selected): `get_metadata`
   shows the user's current selection at the top of its answer. Most precise.

If several layers fit, show the options briefly and ask. Highlight a whole
visible block (a card, a button, a row), not a text label inside it.

### Swappable screen

A mockup normally has the interface baked into its picture. With
`"swappable": true` the plugin leaves the screen as a separate layer named
`Screen`, with the interface as its image fill. In the front view it is one
vector; in the side views it is a group with a 3D-transformed layer inside. The
user can replace the picture by hand in Figma (Upload, or paste an image over
the selected layer) and the new interface lands at the same angle.

This is meant for manual edits, so **use it only when the user asks for it**
("swappable screen", "screen as a separate layer", "so I can swap the interface
myself") and never offer it on your own. Do not edit the `Screen` layer through
`use_figma`: to change the interface, redraw the mockup with `replace` and a new
`source`. A mockup that is swappable stays swappable on `replace` unless the item
says `"swappable": false`. In this mode the glare is not drawn.

If the Figma file has no 3D transforms, or the angle cannot be built as a layer,
the mockup is inserted flat (baked) and the result carries a `warning`; pass it on
to the user in one sentence.

### Height fitting

Designs are not always drawn to the device screen: Android screens are often
360×732 or 360×800 while the mockup needs 360×776. Before export the plugin fits
such a frame: it clones it off-canvas, resizes the clone to the template's
`frame` height for the item's colour (the background stretches or shrinks,
layers pinned to the bottom such as a tab bar move with the bottom edge),
exports the clone and deletes it. **The frame in the file never changes.**

Fitting applies only when the width matches the template exactly and the height
differs by up to 15% either way. Width is never stretched. The design is always
pinned to the top of the screen. It is on by default; `"fit": false` turns it
off for an item. Highlights are measured
on the fitted copy, so a tab bar highlight moves down together with the tab bar.

## status — progress and result

```json
{"id":"req-…", "state":"running", "at":1790000000000,
 "done":3, "total":5, "ok":3,
 "results":[{"i":0, "id":"20:1"}, {"i":1, "error":"Frame 10:26 not found"},
            {"i":2, "id":"20:9", "replaced":"12:5", "warning":"…"}]}
```

`state`: `running` → `done` (or `failed` if the whole request failed, then with
`error`). `done` also has `failed` — the number of failed items. `results[].i` is
the item index, `id` the created mockup, `warning` something worth telling the
user.

## params — on every mockup

```json
{"v":1, "source":"10:62", "template":"iphone-right", "color":"<colour>",
 "fitted":false, "glass":false, "cover":false, "coverSolo":true, "vector":false,
 "highlights":[{"x":16, "y":100, "w":370, "h":80, "r":24}]}
```

`vector` is `true` when the screen is a swappable layer (the `swappable` item
field); mockups made by older versions have no `vector`, which means `false`.

`dy` appears in a highlight only when the offset was set by hand; on `replace`
such highlights keep it, the rest get the automatic offset again.

A mockup made by the plugin is recognised by non-empty `params`, including ones
inserted by hand. `source: null` — the design was loaded from disk; it can only
be redrawn with a new `source`. `highlights` are in pt of the exported frame. In
mockups made by older versions `highlights` is a number: such highlights cannot
be restored on redraw — warn the user.

## Workflow

1. **Link.** `fileKey` and `node-id` from the URL (`10790-24017` → `10790:24017`).
   No link — ask for one.
2. **One read-only call:** `manifest`, `status`, and the frames of the page or
   section — id, name, type, size, position, parent, `params`.
3. **Parse.** Turn the instruction into a table "frame → template, colour,
   highlights, place". Ambiguous (which frames, which angle, which element,
   order) — show the table briefly and ask. Unambiguous — go on.
4. **Request.** Write `request`. Place the row so it does not overlap the
   frames: e.g. `y` = bottom of the lowest frame + 200.
5. **Wait.** Read `status` every ~5 s. No status with this `id` after 15 s — the
   plugin is closed: ask the user to open it in this file (Plugins menu, or the
   plugin's button in the right panel when nothing is selected — it opens as a
   small widget that can stay open in a corner). The request waits in the file;
   do not rewrite it.
6. **Result.** `done` → check `results`, report briefly; explain errors and
   warnings and offer a fix.

Move, arrange, rename, group, delete mockups yourself through `use_figma`, no
request needed. Redraw (angle, colour, screen, highlights) — only by request.

## Snippets

Read (page `PAGE_ID`):

```js
const page = await figma.getNodeByIdAsync("PAGE_ID");
await page.loadAsync();               // loads the page without switching the user to it
const g = k => figma.root.getSharedPluginData("mockupautopilot", k);
const frames = page.children.map(n => ({ id: n.id, name: n.name, type: n.type,
  x: Math.round(n.x), y: Math.round(n.y), w: Math.round(n.width), h: Math.round(n.height),
  params: n.getSharedPluginData("mockupautopilot", "params") || null }));
return { manifest: g("manifest"), status: g("status"), frames };
```

For a section — the same over `section.children`.

Layers of a frame, to find a highlight (`FRAME_ID`):

```js
const f = await figma.getNodeByIdAsync("FRAME_ID");
const fb = f.absoluteBoundingBox, out = [];
// One pass over the tree: a layer's text is gathered from its children on the
// way back, hidden layers are skipped with everything inside them.
const walk = n => {
  if (n.visible === false) return "";
  const b = n.absoluteBoundingBox;
  const rec = n !== f && b && b.width >= 16 && b.height >= 16 && out.length < 400
    ? { id: n.id, name: n.name, type: n.type, x: Math.round(b.x - fb.x), y: Math.round(b.y - fb.y),
        w: Math.round(b.width), h: Math.round(b.height), text: "" } : null;
  if (rec) out.push(rec);
  let text = n.type === "TEXT" ? n.characters : "";
  if ("children" in n) for (const c of n.children) {
    const t = walk(c);
    if (t) text += (text ? " | " : "") + t;
  }
  text = text.slice(0, 200);
  if (rec) rec.text = text.slice(0, 80);
  return text;
};
walk(f);
return out;
```

Write a request:

```js
const request = { v: 1, id: "req-" + Date.now(), layout: { x: 0, y: 1100 }, items: [ /* … */ ] };
figma.root.setSharedPluginData("mockupautopilot", "request", JSON.stringify(request));
return { id: request.id };
```

Status:

```js
return figma.root.getSharedPluginData("mockupautopilot", "status");
```
