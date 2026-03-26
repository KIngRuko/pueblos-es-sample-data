# Schema

## Fields

- `codigo_ine`: official 5-digit INE municipality code
- `comunidad`: autonomous community slug used internally by the project
- `provincia`: province name
- `comarca`: county or district label when available
- `municipio`: municipality name
- `slug`: municipality slug
- `poblacion`: population value available in the source record
- `poblacion_ine_anyo`: year of the population field
- `altitud_m`: altitude in meters when available
- `lat`: latitude in decimal degrees
- `lon`: longitude in decimal degrees
- `tipo`: internal settlement type label
- `costa`: whether the municipality is marked as coastal
- `montana`: whether the municipality is marked as mountainous

## Notes

- Empty values are kept empty in CSV and serialized as `null` in JSON when appropriate.
- `comarca` is kept as-is from the source record and is not normalized across regions.
- `comunidad` is a project slug, not a display label.
