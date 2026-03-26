# Pueblos Españoles Sample Data

Small public sample dataset from [Pueblos Españoles](https://pueblosespanoles.es).

This repository publishes a limited, structured sample of Spanish municipalities for transparency and light reuse without exposing the full project.

What is included:
- `100` municipalities total
- `2` municipalities per province
- Basic structured fields only
- CSV and JSON formats

What is not included:
- editorial articles
- images
- prompts or internal workflows
- admin or publishing tooling
- the full dataset

## Files

- `data/sample_municipalities.csv`
- `data/sample_municipalities.json`
- `SCHEMA.md`
- `DATA-LICENSE.md`

## Selection method

The sample is deterministic:

1. Records are normalized to ensure a valid province and official INE municipality code.
2. Municipalities are grouped by province.
3. The first `2` municipalities per province are selected by ascending INE code.

This is a sample for inspection and testing, not a representative ranking or a marketing shortlist.

## Attribution

If you reuse the sample dataset, attribute it as:

`Pueblos Españoles — https://pueblosespanoles.es`

## Licenses

- Code and repository files: `MIT` in `LICENSE`
- Dataset in `data/`: `CC BY 4.0` in `DATA-LICENSE.md`
