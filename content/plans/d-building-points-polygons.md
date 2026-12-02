---
source: report/plans/d-building-points-polygons.md
date: 01-12-2026
kind: plan
comments: true
generated: 2026-12-02T09:11:56
---

# Zenrin points and Kihon buildings

<p class="doc-meta"><span class="chip chip-plan">Plan</span> <span class="chip chip-lane">Inbox</span> <span class="chip chip-project">Doctoral</span> <span class="chip chip-date">01-12-2026</span></p>

A first look, for all of Japan, at how two building maps fit together before they are joined. Kihon Chizu (the national base map of GSI, the Geospatial Information Authority of Japan) has the shape of each building but no information about it. Zenrin Building Point has one point per building with information: area, floors, building class, uses and name. The aim is a building layer with both: Kihon shapes with Zenrin information. Nothing is joined yet.

## In short

- 70.2 million Kihon buildings and 39.8 million Zenrin points, all of Japan.
- 87% of the Zenrin points lie inside a Kihon building. Most of the others are within 10 m of one.
- Where a building has exactly one point, the two maps agree on its size (median ratio 1.0).
- About half of the Kihon buildings have no point. Most of them are small (under 50 m²) or open-sided (a roof without side walls, 無壁舎). What they are used for is not in either dataset. *Assumption:* many are sheds, carports and similar outbuildings.
- A Voronoi rule (below) can give almost every Kihon building a point. With a limit of 30 m, 92% of the buildings get one.

## Points inside buildings

- **87.2% of the Zenrin points** lie inside exactly one Kihon building.
- **12.8% lie outside every building.** Most are close: 3.6% of all points are within 1 m of a building, and 9.7% within 10 m. Only 0.09% are farther than 100 m.
- **Cities match best.** In the densest areas 91% of the points lie inside a building; in the sparsest rural areas only 39%. Rural Kihon buildings are often drawn from the coarse 1:25,000 map.
- **By prefecture** the share goes from 75% (Miyagi) to 93% (Aichi). Hiroshima has 87%.

![](../figures/match_rates.png)

## Buildings with a point

- **52% of the Kihon buildings have no point inside**, 46% have one, and about 1% have several.
- **The type matters.** 85% of fire-resistant buildings have a point, 52% of ordinary buildings, and only 1.4% of open-sided buildings (無壁舎: a roof without side walls). Kihon gives only these four types, not the use of a building. *Assumption:* open-sided buildings are mostly carports, bicycle shelters and similar.
- **The size matters.** Under 20 m², fewer than 1% of the buildings have a point; from 50 m² up, about 70%.
- **Same size in both maps.** For the 32.5 million buildings with exactly one point, the area in Zenrin is within ±19% of the Kihon area for 69% of them, and within ±41% for 87%.

![](../figures/area_ratio.png)

## Voronoi rule

The idea: draw a Voronoi cell around every Zenrin point (the area closer to that point than to any other point). Each Kihon building takes the information of the cell that covers the largest part of it. Buildings with no point inside then also get information, from the nearest building around them.

To stop the cells from reaching too far in open land, each cell is cut to a circle of radius R around its point. A building farther than R from every point gets no information. Four values of R were tried.

| R     | Buildings that get a point | Of those with no point inside | Building split between 2 or more cells | Most buildings won by one point |
| ----- | -------------------------- | ----------------------------- | -------------------------------------- | ------------------------------- |
| 10 m  | 75%                        | 52%                           | 31%                                    | 17                              |
| 30 m  | 92%                        | 86%                           | 44%                                    | 41                              |
| 50 m  | 96%                        | 91%                           | 45%                                    | 66                              |
| 100 m | 98%                        | 96%                           | 45%                                    | 284                             |

- **Buildings with one point inside keep their own point** in 99.9% of cases, so the Voronoi rule agrees with the simple point-in-building rule where both apply.
- **Above 30 m the gain is small but the risk grows.** Coverage rises only a few points, but in rural areas one point then gives its information to up to 284 buildings.
- **One point, several buildings.** At R = 30 m, 43% of the winning points win more than one building. The extra buildings then get the information of a neighbouring building.
- **Which information they get (Hiroshima, mesh 5132, R = 30 m).** 431,766 of 1.1 million Kihon buildings get their point from outside, through the Voronoi rule. About 71% of them take the information of a Zenrin "private house" (class 1001), whether the Kihon building is open-sided, under 20 m², or neither. So a small or open-sided structure next to a house is labelled a house.
- **The same for all of Japan.** At R = 30 m, 47.5% of the Kihon buildings keep their own point, 44.9% get a point from outside and 7.5% get none. Of those that get a point from outside, 72.8% take a "private house" (1001) point: 71% of the open-sided ones, 74% of those under 20 m² and 73% of the others. With a larger R the share falls only a little (77% at 10 m, 70% at 100 m).

![](../figures/winner_classes.png)

## Zenrin building classes

The meaning of the Zenrin columns comes from Zenrin's specification (建物ポイントデータ2026 仕様書, 03-08-2026).

- **Building class (建物分類)** has 39 codes in four groups:
    - housing (1001 private house, 1002 condominium, 1003 apartment, 1004 public housing estate, 1005 dormitory or company housing, 1006 housing-type building, 1008 shop with a home);
    - business (2001–2027, for example 2001 restaurants, 2010 supermarkets, 2013 infrastructure such as power, gas and petrol stations, 2018 medical and welfare, 2020 education, 2026 religious buildings, 2027 other businesses);
    - commercial and office mixes (3001–3004);
    - 9999 other.
- **A building with no name and no occupant data** gets class 1001 (private house) when it is 10–100 m² and under 4 floors; otherwise it gets 9999 (other). So class 1001 does not always mean someone lives there.
- **Class, area and floors are estimates.** Zenrin says so in its notes (注意事項 2 and 3). Floors are 0 when not known, and the floor area then assumes 2 floors.
- **Sources:** Zenrin's Zmap-TOWN II map (May 2026) and its company database 企業サーチデータ (April 2026).
- **Inside shares by class:** 72–95% of each class's points lie inside a Kihon building. The lowest are 2013 infrastructure (72%) and 2026 religious buildings (72%). *Assumption:* petrol stations, shrines and temples are often roofs or grounds that Kihon draws differently.

![](../figures/voronoi_r.png)

## Open questions

1. **Join rule.** Point inside the building only, the nearest building within some metres, or the Voronoi rule?
2. **Radius.** If Voronoi: which R? 30 m looks like the point where the gain levels off.
3. **Small and open-sided buildings.** In all of Japan about 71–74% of them would be labelled "private house" through the Voronoi rule. Should they take the information of the building next to them, or stay without information?
4. **Several points in one building.** About 1% of the buildings have more than one point. Add their areas and counts, or keep the largest?



Part of [Doctoral plan](../threads/d-doctoral-plan.md).


<div class="backlinks" markdown>

**Linked from** [Non-overlapping entity layers](d-entity-layers.md)

</div>
