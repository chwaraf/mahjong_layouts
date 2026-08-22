# Mahjong Layout Catalogue — Formal Specification

This document specifies how another AI or program must interpret `mahjong-layout-config.json` without guessing from visual HTML.

## 1. Deal constants

A deal has exactly **72 physical tiles**: 36 face identifiers, each appearing exactly twice. The holding bar has capacity 5. A click on a face already in the bar immediately clears the pair; otherwise the selected face occupies one bar slot. A state with a sixth unmatched face is invalid.

## 2. Coordinate system

Each layout has an ordered mask `cells`, where a cell is `[x,y]` on a nominal 6×6 footprint:

- origin `(0,0)` is the upper-left;
- `+x` moves right and `+y` moves down;
- `z=0` is the base layer and higher `z` values are above it;
- a logical tile footprint is one unit wide by one unit high.

`layerOffset` is **rendering only**:

```
renderX = logicalX + z * layerOffset.x
renderY = logicalY + z * layerOffset.y
```

It must not by itself make a blocking tile non-blocking. Collision / free-side calculations use logical geometry.

## 3. Gallery-to-deal projection (exact silhouette mapping)

The gallery card can show a reference density `visualTileCount`, while every playable deal has exactly 72 tiles. A consumer must preserve the gallery blueprint rather than independently redistributing tiles by layer.

Let `V = visualTileCount`, `L = max(2, maxLayers)`, and `B = min(cells.length, ceil(V/L))`. For playable deal index `i = 0 … 71`:

```
s = floor(i × V / 72)                 # source blueprint index
z = min(L, 1 + floor(s / B))
[x, y] = cells[s mod B]
p = 0.13 × (z − 1)
renderX = x + (3 − x) × p + 0.048 × (z − 1)
renderY = y + (3 − y) × p − 0.193 × (z − 1)
```

The equations are the generic gallery renderer expressed in 6×6 cell units. Thus the deal is a 72-tile proportional sampling of the gallery silhouette; it is not a new, independently shaped board. Logical collision coordinates remain `[x,y,z]`.

## 4. Selectability predicate

A tile is selectable if and only if:

1. no remaining tile on a higher layer geometrically covers it; and
2. at least one horizontal side is free—there is no remaining tile touching its left side **or** no remaining tile touching its right side at the same layer.

The generator creates a legal witness removal sequence. The independent DFS solver validates the holding-bar state graph.

## 5. Layout semantics

- `pattern`: stable visual-mask identifier.
- `cells`: authoritative coordinate mask. Never infer the mask from a title.
- `maxLayers`: desired vertical complexity, used by the 72-position expansion.
- `localCenters`: count of intentionally separate raised regions. Values above 1 mean upper layers should remain around their own local cluster rather than converge to board centre.
- `geometry.transform`: the canonical transformation applied to a source family: `identity`, `rotate90`, `rotate180`, or `rotate270`.
- `visualTileCount`: gallery-design density reference; it is not the fixed 72-tile deal count.

## 6. Machine workflow

1. Read a layout record by `id`.
2. Expand its mask to 72 logical positions.
3. Generate 36 pairs and a witness sequence using legal removals.
4. Run a full solver over `(remaining positions, holding bar)` states.
5. Save `layout`, `rule`, `positions`, `tiles`, and `witness` in the exported deal JSON.

A consumer must never claim a layout is solvable merely because it has a mask: it must validate the actual tile assignment and rule set.
