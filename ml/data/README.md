# /ml/data

Training data and spider species database.

## Contents (planned)

### Training Data
- `images/` - Spider photos organized by species (not committed to git)
- `train.csv` - Training set image paths and labels
- `val.csv` - Validation set
- `test.csv` - Test set

### Species Database
- `species.json` - Complete spider species information

## Species Database Schema

```json
{
  "species_id": "latrodectus_mactans",
  "scientific_name": "Latrodectus mactans",
  "common_name": "Southern Black Widow",
  "family": "Theridiidae",
  "distribution": ["North America"],
  "typical_size_mm": { "min": 8, "max": 15 },
  "venom_rating": 9,
  "web_builder": true,
  "hunting_style": "ambush",
  "stat_ranges": {
    "venom": { "min": 8, "max": 10 },
    "speed": { "min": 3, "max": 5 },
    "webCraft": { "min": 7, "max": 9 },
    "ambush": { "min": 7, "max": 9 },
    "durability": { "min": 2, "max": 4 },
    "size": { "min": 2, "max": 3 },
    "aggression": { "min": 4, "max": 6 },
    "intelligence": { "min": 5, "max": 7 }
  }
}
```

## Data Sources

- [iNaturalist](https://www.inaturalist.org/) - Community verified spider photos
- [World Spider Catalog](https://wsc.nmbe.ch/) - Taxonomic reference
- [BugGuide](https://bugguide.net/) - North American species

## Note

Image data is too large for git. Use a separate storage solution or download script.
