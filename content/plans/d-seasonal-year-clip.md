---
source: report/plans/d-seasonal-year-clip.md
date: 26-11-2026
kind: plan
comments: true
generated: 2026-12-02T09:11:56
---

# Full-year MILES clip

<p class="doc-meta"><span class="chip chip-plan">Plan</span> <span class="chip chip-lane">On-going</span> <span class="chip chip-project">Doctoral</span> <span class="chip chip-date">26-11-2026</span></p>

Sensei asked to scale the seasonal work ([Seasonal variance](d-seasonal-variance.md)) up from four typical weeks to the whole year, inside the MAPPLE map area. This note reports the first step: cutting the full MILES data down to that area. No stays and no model yet.

## In short

- All MILES data from August 2023 to December 2024 (17 months) is cut to the 4 MAPPLE map tiles.
- 516 days have data, with 177 million GPS points. The cut data is 10.3 GB.
- The cut data matches the four season weeks used so far.
- Several problems were found in the raw data. Nothing was changed because of them yet.
- **Overview:** phones record about every 40 seconds in every month, as in the season weeks, so the stay detection settings fit the whole year. Walk labels fade out from July 2024, iPhones had two gaps, and most people are in the data only for a short time.

## What was done

1. **Area.** The 4 MAPPLE tiles are the same tiles as the street map of the framework (codes 5132431–5132434, central Hiroshima, about 106 km²).
    - The tile codes use the old Japanese map datum (Tokyo datum). The official conversion grid of the Geospatial Information Authority of Japan (TKY2JGD) moves them to today's coordinates: about 225 m west and 362 m north.
    - In the map projection of the project (EPSG:32653) the tiles also turn by about 1.5 degrees.
    - Check: the points where MAPPLE streets are cut at the tile borders lie exactly on the new tile borders (0.00 m).
    - The new area covers almost the same ground as the old study area of the season weeks (96% overlap).
2. **Cut.** Every GPS point of every day is kept if it lies inside the 4 tiles. Nothing else is filtered: no thinning, no trip labels.
3. **Output.** One file per day, all in one format. The two data deliveries (before and after August 2024) use different column names; they now share one set of columns.
4. **Checks.**
    - **Same as the season weeks:** for the five weeks used so far (winter, spring, summer, autumn 2023, autumn 2024), every old point inside the tiles is in the new data. The new data has 2–17 more points per week. All of them lie in the small part of the tiles that the old study area did not cover.
    - **Same people across the delivery change:** 53% of the July 2024 users are seen again in August 2024. Other pairs of months give 43–55%. So the user IDs did not change with the new delivery, and people can be followed over the whole period.

![](../figures/points_users_per_day.png)

## Problems found in the raw data

1. **Missing days.** 15, 16 and 25 May 2024 have no data at all. Every other day is complete (24 hours).
2. **Damaged files.** 6 of about 2.6 million raw files (August–October 2023) cannot be read, fully or in part. The readable part is kept; the rest is skipped and listed. The loss is very small.
3. **Days written twice.** On 18 days in 2024 the raw data holds most points twice: 20 May, 25–29 June, 1–5 and 16–20 August, 1 October and 1 December.
    - Exact copies (4.2 million points) are removed.
    - 449,616 points have the same user and the same second as another point but differ a little: the phone carrier, the phone model, or the position (up to about 56 m). These points appear **only** on the days written twice, so they come with the second copy. They are kept for now.
    - 16–20 December 2024 also have a few extra copies (removed).
4. **iPhones in mid-December 2024.**
    - On 13 December iPhones record a point about every 10 seconds instead of every 40 seconds, so that day has twice the usual number of points.
    - From 14 December 14:00 (Japan time) almost no iPhone sends data, until 16 December, when part of them come back.
    - Android phones are not affected.
5. **One low day.** 30 August 2024 has about 30% fewer users than the days around it, although its data is complete. Perhaps the typhoon that crossed western Japan in those days.
6. **Fewer people over time.** Users per day fall from about 4,800 (August 2023) to about 3,100 (January 2024), 2,000 (August 2024) and 1,100 (December 2024). About half of the users of one month are seen again the next month, and fewer new users join than leave. A season in 2024 therefore has fewer people than the same season in 2023.

## Overview

After the cut, the data was looked at month by month, in the same way as the four season weeks before stay detection. Four parts: how often phones record a point and how exact the points are; the people in the data; trip labels and phone types; and where people are (a map, kept local).

### Recording and accuracy

- **Phones record about every 40 seconds in every month.** The time between two points of a person who is not moving is 40–42 seconds (median) from August 2023 to December 2024. iPhones record every 40 s, Android phones every 42–45 s.
- **Every month looks like the season weeks.** So the stay detection settings work the same over the whole year. With the 30 s setting, the shortest possible stay is about 12 minutes; with the 1 min setting about 4 minutes.
- **Accuracy.** 14–18% of points have an accuracy value of 100 m or more. Summer 2024 has the most (18%), winter 2023/24 the fewest (14%).
- **Check.** The months of the season weeks give the same numbers as the weeks themselves.

### Trip labels and phones

The trip label is the travel mode the data provider attaches to moving points (walk, car, train, and so on).

- **Walk labels fade out from July 2024.** Walk is about 7% of points until May 2024, 2% in July and August, and below 1% from October. This starts before the new data delivery (August 2024).
- **From 8 October 2024 more points have no trip label** (about 78% instead of 62%). Probably more moving points are now left without a label: the distance between "still" points grows from about 2 m to about 5 m. Stay detection does not use the labels, so it is not affected.
- **iPhones:** about three in four users have an iPhone, but iPhones give fewer than half of the points.
- **iPhones sent half their usual points from 26 May to 12 June 2024.** The number of iPhone users did not change. This is a second iPhone problem, besides mid-December 2024 (see above).
- **Same-second points** appear only on the days written twice (see above), never on other days.
![](../figures/overview_monthly.png)

### People in the data

- **72,554 people** appear at least once.
    - Most appear only briefly: half of them on 2 days or fewer, and a quarter on one day only.
    - About one in ten appears on 30 days or more.
- **The long-term people are the early ones.**
    - Of the people already in the data in August 2023, 44% are still seen a month later, 19% a year later and 10% after 16 months.
    - People who join later leave much faster: only 7–21% of them are seen the month after they join.
- **Fewer people join over time:** about 8,000 new people in September 2023, 800 in December 2024. This is why the number of users per day falls.
- **August 2024:** more people leave after August 2024 (4,300) than in the months around it (about 3,000).

![](../figures/panel_users.png)

### Where people are

A map of 250 m squares shows the share of each season's users seen in each square. Squares with fewer than 10 users are left blank. The pattern is the same in every season: the city centre and the station area, the main roads, and the rail lines. The map stays local.

## Stay detection

A stay is a place where a person stays for a while. It is found with ST-DBSCAN, a method that groups points close in both place and time. The settings are the 30-second row of Kato et al. (2024): at least 18 points within 70 m and 1,100 seconds. All other rules are those of the season weeks ([Seasonal variance](d-seasonal-variance.md)). Every point is used, trip labels or not; a stay cut at midnight is joined again when it is clearly the same stay; moving points at the start and end of a stay are dropped.

- **657,075 stays from 18,750 people** over the 17 months. Half of the stays last 40 minutes or less; one in ten lasts 3 hours or more.
- **The number of stays falls with the number of people,** from about 2,000 a day in autumn 2023 to about 600 a day in December 2024.
- **Per person the stays look the same in every month.** About 0.5 stays per person per day, and a median length of 38–41 minutes.
- **Most people only pass through.** About three in four of the people seen in a month have no stay inside the area.
- **Same as the season weeks.** For the four season weeks, 98–99% of the stays are exactly the same as before. The rest are on days when a person was partly outside the 4 tiles: the old study area was a little larger.
- **iPhone problem days.** On 14 December 2024, when iPhones record every 10 seconds, there are three times as many stays as usual, and they are much shorter (median 11 minutes). This is caused by the phones, not by people. The day is kept and marked. Days written twice also give a few more stays.

![](../figures/stays_monthly.png)

## Home and work

Every stay now carries a label: home, work or other. The rule is the same as in the season weeks ([Seasonal variance](d-seasonal-variance.md)), applied per person per month:

- First, the stays of a person that lie within 70 m of each other count as one place.
- **Home** is the place where the person spends the most time at night (22:00–06:00), at least 1 hour in the month.
- **Work** is another place where the person spends the most time on weekdays from 09:00 to 18:00, on at least 2 different weekdays and for at least 2 hours.
- Every other stay is **other**.

Results:

- **About half of the stays are home or work:** 20% home, 28% work, 52% other.
- **By time the picture changes:** home and work take three quarters of the time spent in stays (39% home, 35% work), because they are longer. The median length is 64 minutes for home, 54 minutes for work and 31 minutes for other stays.
- **The shares are about the same in every month.**
- **Most people have no home or work in the area.** In a month, only 13–17% of the people with a stay have their home inside the 4 tiles, and 14–17% their work. Homes and workplaces outside the area cannot be seen.
- **Check:** 4 in 10 home stays include night time (1 in 100 work stays), and two thirds of the work stays start on a weekday between 09:00 and 18:00.
- **December 2024:** more people have a home in the area that month (17%, against about 14%). This is not caused by the iPhone problem days: without 13–15 December it stays at 18%. The reason is not known.
- **Compared with the season weeks:** a month has more home stays (19–21% of stays, against 15–18% in one week) and a smaller share of people with a work place (16–17%, against 19–21%). The shares are not expected to be equal, because the period is longer.

![](../figures/home_work_monthly.png)

## Open questions

1. **Same-second points.** Keep them, keep one per second, or leave the 18 days written twice out?
2. **iPhone gaps.** Leave out 26 May – 12 June 2024 and 13–15 December 2024, or only the iPhones on those days?
3. **Who to compare.** Compare seasons with everyone (as now), or only with the long-term people (for example those seen in at least 6 months)?
4. **Missing and low days.** Leave them out of the daily figures, or just mark them?
5. **Home and work over the year.** Now found per person per month. Is a month the right period, or should it be a season or the whole year?

## Next

The framework on the year's stays: which stays are inside buildings, compared across the seasons without home and work.



Part of [Doctoral plan](../threads/d-doctoral-plan.md).
