---
title: "Edmonton revenue per acre"
description: "Where Edmonton's property-tax revenue comes from, mapped per acre from open data, as an interactive 3D map that rebuilds itself every week."
year: 2026
period: "2026–"
status: "active"
tags: ["python", "geopandas", "deck.gl", "open data", "municipal finance"]
repo: "https://github.com/PeterFriedrich/edmonton-tax-viz"
url: "https://peterfriedrich.github.io/edmonton-tax-viz/"
featured: true
order: 10
thumbnail:
  src: "./edmonton-tax-viz-thumb.png"
  alt: "Close-up of the 3D map: Edmonton's neighbourhoods as raised blocks coloured from purple to pale yellow, the tallest and brightest clustered near the centre."
---

An interactive 3D map of municipal property-tax revenue per acre for every
neighbourhood in Edmonton, built entirely from the City's open data.
[Open the live map](https://peterfriedrich.github.io/edmonton-tax-viz/).

![3D map of Edmonton titled "Edmonton: City Taxes per Acre". Each neighbourhood is a raised block, coloured from purple to pale yellow and taller where city tax per acre is higher; the tallest, brightest blocks cluster near the centre. Surrounding municipalities such as St. Albert and Sherwood Park are labelled, and the Money lens is selected.](./edmonton-tax-viz.png)

## What it does

Published studies have costed suburban growth in Edmonton: one found costs
exceeding revenues by nearly $4 billion over 60 years across 17 planned
developments. Those are long-run cost projections. This project maps the
**revenue** half of the question: what each neighbourhood pays today, per acre,
broken out by development pattern. No comprehensive public revenue-per-acre
analysis had been published for Edmonton.

The map has four lenses:

- **Money**: municipal levy (or assessed value) per acre, with a land-use
  set-aside layer and a residential-only view.
- **Development**: new dwelling units and permits per acre, with a per-year
  history for each neighbourhood.
- **Services**: the city-maintained road network and its modelled cost, plus
  modelled stormwater, water/sanitary and fire-rescue demand per acre.
- **Ratio**: revenue per metre of neighbourhood road.

A grid view renders the same metric in 100 m or 50 m cells, the resolution at
which a single high-value parcel stops being averaged into its neighbours.

## How it works

The method follows the revenue-per-acre framework developed by
[Urban3](https://www.urbanthree.com/) and popularised by Strong Towns: the
per-account municipal levy (assessed value × the class mill rate) divided by
land area. The denominator toggles between **ground acres** (neighbourhood
boundary area) and **parcel acres** (deduplicated titled lot area, the
Urban3-style "developable land" view).

It is Python end to end (pandas, geopandas, shapely) with deck.gl in the
browser and no desktop GIS. The whole pipeline regenerates from ~440,000
property assessment records and the other open datasets in one command, and a
weekly GitHub Action rebuilds the data and redeploys the map.

## The data problem

Most of the work is data, not analysis. Edmonton moved parcel boundary geometry
to AltaLIS in 2021, so it is no longer free; the project works at neighbourhood
level and uses the still-open lot *areas* for the parcel-acre denominator and
the grid views.

Using the data closely turned up defects only the City can fix, each written up
as a standalone, reproducible report that recomputes its figures and asserts
its own invariants:

- [The current assessment roll is published under the wrong coverage year](https://peterfriedrich.github.io/edmonton-tax-viz/notebooks/roll-year-metadata.html)
- [Whole buildings are missing from the 2024 slice of the historical roll](https://peterfriedrich.github.io/edmonton-tax-viz/notebooks/historical-2024-gap.html)
  (2,448 accounts across 188 neighbourhoods are missing from the 2025 slice,
  nearly all of them from 2024 too)
- [What public data can and cannot say about tax-exempt property](https://peterfriedrich.github.io/edmonton-tax-viz/notebooks/exemption-uncertainty.html)
- [Edmonton's open data covers two school authorities, not all of them](https://peterfriedrich.github.io/edmonton-tax-viz/notebooks/school-coverage-gap.html)
- [Edmonton's building permits put several neighbourhoods in a one-neighbourhood field](https://peterfriedrich.github.io/edmonton-tax-viz/notebooks/permit-neighbourhood-list.html)

## What it gets wrong

The cost side is deliberately narrow. Each service is a separate figure shown
against the levy as magnitude, labelled *modelled, not billed*, and never summed
into a single cost number. The break-even work covers 15.5% of the City's
budget and says so rather than extrapolating. Per-parcel exemption status isn't
published anywhere, so which land is actually taxed can't be stated. The map
does not rule on whether any neighbourhood pays its way; getting to that
comparison needs data the City holds and doesn't release.

This is an independent project, not affiliated with or endorsed by the City of
Edmonton.
