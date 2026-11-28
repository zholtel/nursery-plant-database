# Nursery Plant Database

Growing requirements for about 4,600 commercially available plants and named varieties: USDA zones,
soil moisture, light, chill hours, fertilizing schedule, mature size, container suitability and traits.
Used as the plant database for the My Garden app, which downloads `nursery_plants.json` from this repository.

Rows are either curated by hand or compiled from public catalog listings (Nature Hills, Stark Bro's,
Fast Growing Trees). Fields a listing didn't state are filled from the plant type and named in each
row's `estimated` list. Values are typical ranges; check local guidance before planting.

Updated monthly.

## cannabis_strains.json (optional add-on)

368 single-strain cannabis seed listings from ILGM (no packs or mixes), in the same format as
`nursery_plants.json` plus a `cannabis` object: seed type, genotype, lineage, THC %, CBD level,
effects, flavors, terpenes, yield, flowering days, seed-to-harvest estimate, grow methods, light
schedule, difficulty and climate. The My Garden app downloads it only when the add-on is turned on.
