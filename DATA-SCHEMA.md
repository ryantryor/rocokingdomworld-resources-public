# Data Schema Reference

This file documents public-facing schema examples for the live Roco Kingdom World resources.

These schemas describe field intent. They are not a dump of the production database.

## Pokedex Record

```json
{
  "id": "1",
  "number": "NO001",
  "slug": "dimo",
  "name": {
    "en": "Dimo",
    "zhHans": "迪莫",
    "zhHant": "迪莫"
  },
  "types": ["Light"],
  "totalStats": 450,
  "pageUrl": "https://rocokingdomworld.org/pokedex/dimo"
}
```

### Fields

- `id`: Internal display id.
- `number`: Pokedex number as shown to players.
- `slug`: Stable URL slug.
- `name`: Localized names.
- `types`: Spirit types.
- `totalStats`: Optional stat summary.
- `pageUrl`: Canonical live page URL.

## Egg Identifier Record

```json
{
  "spiritSlug": "dimo",
  "name": "Dimo",
  "egg": {
    "size": "small",
    "heightMin": 0.2,
    "heightMax": 0.3,
    "weightMin": 1.5,
    "weightMax": 2.5
  },
  "source": "community verified sample"
}
```

### Fields

- `spiritSlug`: Matching Pokedex slug.
- `name`: Human-readable spirit name.
- `egg.size`: Optional size label.
- `egg.heightMin` / `egg.heightMax`: Observed height range.
- `egg.weightMin` / `egg.weightMax`: Observed weight range.
- `source`: Public note about the source class, not private collection metadata.

## Traveling Merchant Snapshot

```json
{
  "status": "open",
  "round": 3,
  "timezone": "Asia/Shanghai",
  "startedAt": "2026-05-21T08:00:00Z",
  "nextRefreshAt": "2026-05-21T12:00:00Z",
  "items": [
    {
      "name": "Sample Material",
      "price": 500,
      "limit": 100,
      "category": "Material"
    }
  ]
}
```

## Map Marker Record

```json
{
  "category": "Location",
  "subcategory": "Shelter",
  "name": "Sample Shelter",
  "coordinates": {
    "lat": 10.0,
    "lng": 20.0
  },
  "notes": "Sample marker for schema documentation."
}
```

