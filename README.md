# gtfs-shapefile-generator (QGIS)

Python tool that automates the conversion of GTFS public-transport feeds
(`.txt`/`.csv`) into georeferenced shapefiles directly in QGIS. It integrates
`stops.txt`, `shapes.txt`, `trips.txt`, `routes.txt`, `fare_rules.txt` and
`agency.txt`, generating stop points and route lines with complete joined
attributes, loaded automatically into the QGIS project.

> Ferramenta em Python que automatiza a conversão de arquivos GTFS em
> shapefiles georreferenciados diretamente no QGIS, com paradas, itinerários
> e atributos completos já carregados no projeto.

## Features

- Generates a stops shapefile (points) from `stops.txt`
- Generates a route-shapes shapefile (lines) from `shapes.txt` and related files
- Automatic joins on `shape_id`, `route_id` and `agency_id`
- All input attributes are included in the final shapefiles
- Outputs are loaded automatically into QGIS after execution

## Expected GTFS input structure

```text
gtfs_rio-de-janeiro/
├── stops.txt
├── shapes.txt
├── trips.txt
├── routes.txt
├── fare_rules.txt
└── agency.txt
```

## How to use

1. Open QGIS.
2. Open the Python console (`Ctrl+Alt+P`).
3. Set the input and output folder paths at the top of the script to match your data.
4. Run the script. The shapefiles are saved to the output folder and added
   automatically to your QGIS project.

## Requirements

- QGIS installed (the script runs inside the QGIS Python console)
- Python package: `pandas`

## Example

The original example uses GTFS data published by the city of Rio de Janeiro,
but the script can be adapted to any city or GTFS feed.

## Related project

- [generating_routes](https://github.com/camilagoncalves1/generating_routes) —
  plots bus routes from itinerary descriptions.

## Author

Camila Gonçalves — master's student in Remote Sensing at INPE (Brazil)
GitHub: [@camilagoncalves1](https://github.com/camilagoncalves1)

## License

MIT — see [LICENSE](LICENSE).
