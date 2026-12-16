# 🐹 HamsterRouterData

**Offline address search and routing data for Europe, small enough for a phone.**
All 44 countries together take about 630 MB.

- **95 million addresses** with street, house number, postcode and position
- **9 million places**: shops, restaurants, stations, sights and more
- **Roads** with elevation, turn restrictions and ferries

This is the data for HamsterRouter. ( TBA )

## Download a country

You need `curl` and `jq`. Put in the [code of the country](#countries):

```bash
BASE=https://raw.githubusercontent.com/OpenMoof/HamsterRouterData/main
CC=de

curl -sf "$BASE/index.json" -o index.json
for kind in addresses poi graph; do
  file=$(jq -r ".countries.$CC.files.$kind.name" index.json)
  jq -r ".countries.$CC.files.$kind.parts[].sha256" index.json |
    sed -E "s|^(..)|$BASE/parts/\1/\1|" | xargs curl -sf > "$file"
done
```

For Germany this gives you three files:

| File | What it is for |
|---|---|
| `de.ham` | Address search |
| `de-poi.ham` | Places |
| `de-graph.ham` | Routing |

Always take all three from the same version of this repository.

## Countries

| Country | Code | Size |
|---|---|---|
| Albania | `al` | 1 MB |
| Andorra | `ad` | < 1 MB |
| Austria | `at` | 16 MB |
| Belarus | `by` | 7 MB |
| Belgium | `be` | 12 MB |
| Bosnia and Herzegovina | `ba` | 3 MB |
| Bulgaria | `bg` | 4 MB |
| Croatia | `hr` | 4 MB |
| Cyprus | `cy` | 1 MB |
| Czechia | `cz` | 17 MB |
| Denmark | `dk` | 10 MB |
| Estonia | `ee` | 2 MB |
| Faroe Islands | `fo` | < 1 MB |
| Finland | `fi` | 15 MB |
| France, Monaco | `fr` | 88 MB |
| Georgia | `ge` | 3 MB |
| Germany | `de` | 94 MB |
| Great Britain, Isle of Man, Channel Islands | `gb` | 34 MB |
| Greece | `gr` | 10 MB |
| Hungary | `hu` | 7 MB |
| Iceland | `is` | 1 MB |
| Ireland, Northern Ireland | `ie` | 5 MB |
| Italy, San Marino, Vatican City | `it` | 45 MB |
| Kosovo | `xk` | 2 MB |
| Latvia | `lv` | 3 MB |
| Lithuania | `lt` | 6 MB |
| Luxembourg | `lu` | 1 MB |
| Malta | `mt` | < 1 MB |
| Moldova | `md` | 3 MB |
| Montenegro | `me` | < 1 MB |
| Netherlands | `nl` | 24 MB |
| North Macedonia | `mk` | < 1 MB |
| Norway | `no` | 15 MB |
| Poland | `pl` | 41 MB |
| Portugal | `pt` | 11 MB |
| Romania | `ro` | 9 MB |
| Serbia | `rs` | 9 MB |
| Slovakia | `sk` | 8 MB |
| Slovenia | `si` | 4 MB |
| Spain | `es` | 41 MB |
| Sweden | `se` | 15 MB |
| Switzerland, Liechtenstein | `ch` | 12 MB |
| Turkey | `tr` | 22 MB |
| Ukraine | `ua` | 20 MB |

Northern Ireland is part of `ie`, not `gb`.

## How it works

Every file is cut into small pieces, the shards. `index.json` lists them in order:

```
index.json          all countries, their files and the shards of each file
parts/ab/ab12...    the shards
```

To rebuild a file, join its shards. Each is named by the SHA-256 of its contents, so you can check it after the download and
cache it forever. After an update you only download the shards that are new.

<details>
<summary><b>index.json in detail</b></summary>

```json
{
  "format": 2,
  "license": "ODbL-1.0",
  "attribution": ["..."],
  "countries": {
    "de": {
      "name": "Germany",
      "osm": "2026-12-14",
      "box": [5.6, 47.0, 15.2, 55.2],
      "areas": { "80": [11.1, 47.8, 12.0, 48.5] },
      "files": {
        "addresses": {
          "name": "de.ham",
          "size": 29747618,
          "sha256": "...",
          "parts": [{ "sha256": "...", "size": 262144, "areas": ["80", "81"] }]
        }
      }
    }
  }
}
```

| Field | Meaning |
|---|---|
| `osm` | Date of the OpenStreetMap data |
| `box` | Where the country is: west, south, east, north |
| `areas` of a country | The same for each postcode area, such as `80` for 80331 Munich |
| `files` | `addresses`, `poi`, `graph`, and `places`: a list of all towns with their areas |
| `parts` | The shards in order. The path is `parts/<first 2 characters>/<sha256>` |
| `areas` of a shard | The areas it is for. Without it, the shard is for the whole country |

The areas are there for downloading only a region later. HamsterRouter cannot open incomplete files yet.

</details>

## Licence

The data is under the [Open Database License (ODbL) 1.0](LICENSE). You may use, change and share it, also commercially, if
you credit the sources and share changed versions of the data under the same licence.

Please show this credit in your app:

> © OpenStreetMap contributors · Elevation: Copernicus DEM · HamsterRouterData

The full notices are in [NOTICE](NOTICE). Keep that file when you pass the data on.
