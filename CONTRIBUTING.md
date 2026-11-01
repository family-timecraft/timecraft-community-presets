# Contributing to TimeCraft Community Presets

Code contributions are not currently accepted; suggestions, bug reports, and
comments are welcome. Preset and schedule ideas are the heart of this
catalog — please file them as suggestions.

Organization-wide policy (commit conventions, review hygiene, linking rules)
lives in the
[family-timecraft contributing guide](https://github.com/family-timecraft/.github/blob/main/CONTRIBUTING.md);
this file covers only this repository.

## Suggesting presets

Open a suggestion issue describing:

- the applications or schedules it covers (names, executable/app IDs where
  known);
- the target category or schedule shape;
- why it belongs in a community catalog (is it broadly useful and
  non-controversial?).

Maintainers curate the catalog; accepted suggestions are added by
maintainers. Preset data carries no personal or household information —
catalog entries describe applications and schedules in general, never a
specific family's usage.

## Licensing of catalog content

- Preset, rule, and schedule data and their schemas are dedicated to the
  public domain under CC0-1.0 (`LICENSE-DATA`). By suggesting content you
  agree it may be incorporated under that dedication.
- Tooling and code are MIT (`LICENSE`).

## Maintainer working agreements

In addition to the organization agreements:

- Every catalog entry validates against the schema described in
  [docs/README.md](./docs/README.md).
- Entries stay generic: no vendor-specific pricing, no personal data, no
  household-specific schedules.
- The license split above is stated wherever content is published; do not
  mix code and data licensing silently.
