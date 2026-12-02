---
source: report/plans/d-entity-layers.md
date: 01-12-2026
kind: plan
comments: true
generated: 2026-12-02T09:11:56
---

# Non-overlapping entity layers

<p class="doc-meta"><span class="chip chip-plan">Plan</span> <span class="chip chip-lane">Inbox</span> <span class="chip chip-project">Doctoral</span> <span class="chip chip-date">01-12-2026</span></p>

New building, street and open-space layers for the 4 MAPPLE tiles (the study area, 106 km²), made so that every piece of ground belongs to only one entity. The one exception: two streets may overlap, because links meet at intersections. An entity is a place a stay can be assigned to: a building, a street or an open space. These layers are a proposal; the layers used for the master's results are unchanged.

## How they are made

- **Buildings** are the Kihon Chizu building shapes (from GSI, the Geospatial Information Authority of Japan): 122,391 buildings. GSI cuts a building in two where it crosses a map-sheet border; 397 such pieces were joined back into 194 buildings. Where two buildings overlap (920 pairs, 2,624 m² in all, mostly slivers), the overlap goes to the smaller building. *Assumption:* the smaller drawing is the more specific one. The Zenrin information (class, floors, uses) is not joined yet; see [Zenrin points and Kihon buildings](d-building-points-polygons.md).
- **Streets** are the MAPPLE pedestrian-network lines widened to their real width, as before. Where a street overlaps a building, the building keeps that part. *Assumption:* the building shape is surveyed, while the street shape is only an estimate from the width. 2.3% of the street area goes to buildings. 185 short links lie fully inside buildings and are removed; 33,797 links remain.
- **Water** comes from Kihon Chizu (rivers, lakes and the sea), not from the hand-made water layer used before. The old layer had no sea, so Hiroshima Bay would have become one 24 km² "open space". The MAPPLE 2025 water and sea agree with Kihon on 98% of the area.
- **Open space** is everything else: the study area minus buildings, streets and water. Each connected piece is one open space: 12,389 pieces. Pieces under 1 m² are dropped (*assumption*, as in the old layer).

## Checks

- No two entities overlap, except street with street (tolerance 0.01 m²).
- Building 17.1 km², street 8.4 km², open space 50.6 km² and water 30.2 km² add up to the study area.

## Arcades

Kihon draws some roofs without walls (無壁舎, open-sided) as buildings. These include shopping arcades such as Hondori and station roofs. Under the rule "building first", the pedestrian links under them become building: 202 links lie more than half under an open-sided roof.

## Open questions

1. **Building or street first?** In particular under arcades and station roofs: should a covered shopping street count as street or as building?
2. **Overlapping buildings.** Should the smaller building keep the overlap?
3. **Smallest open space.** Is 1 m² the right minimum?
4. **Use for the year's stays.** Should these layers replace the current ones when the full-year stays are scored?



Part of [Doctoral plan](../threads/d-doctoral-plan.md).
