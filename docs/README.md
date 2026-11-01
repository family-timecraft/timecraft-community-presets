# Community Presets — Catalog Documentation

This directory documents the preset catalog: how entries are structured,
validated, and curated.

## Catalog structure

```text
timecraft-community-presets/
├── LICENSE            # MIT — tooling and code
├── LICENSE-DATA       # CC0-1.0 — preset/rule/schedule data and schemas
├── docs/              # this documentation
└── (catalog bundles)  # rule catalogs and schedule templates, as they land
```

Two content families are planned:

1. **Application categorization rules** — declarative matching rules that map
   applications (by executable, app ID, or window class) to TimeCraft tags
   such as education, development, entertainment, and gaming.
2. **Daily schedule templates** — reusable quiet-hours and allowance
   schedules for common household routines.

## Formats

- Entries are declarative data (JSON) validated against schemas that will
  ship in this repository; the schema document lands together with the first
  catalog bundle.
- Rule entries name applications generically and never contain household or
  personal data.

## Curation process

1. An idea is filed as a suggestion issue (see
   [CONTRIBUTING.md](../CONTRIBUTING.md)).
2. Maintainers validate coverage, neutrality, and schema conformance.
3. Accepted entries land as a catalog bundle, dedicated to the public domain
   under CC0-1.0.

## Related documentation

- [Repository README](../README.md) — purpose and license split
- [Organization profile](https://github.com/family-timecraft) — the wider
  TimeCraft platform
