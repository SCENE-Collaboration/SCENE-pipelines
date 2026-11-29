# Changelog

## 0.0.2

### Added

- `files` schema: `File` for files stored outside the database, with stores and locations (#2).
- `video` schema (preliminary): video files, the videos recorded in a session, and processed copies (#16).
- `dlc` schema (preliminary): DeepLabCut projects, the versions of their `config.yaml`, and poses (#15).
- Docs: table definitions and source in the API reference; a guide for videos and DeepLabCut poses (#22).
- Tutorial 02, onboarding demo: a new lab from its raw files to an automated pipeline, with example data and
  the lab's code package `scene_onboarding_demo` (#27).

### Changed

- The MouseAR migration tutorial is now tutorial 03, after the onboarding demo (#27).
- Tutorial 02: clearer structure and step-by-step table diagrams; change style css to larger max width (#29).
- Docs: code blocks in notebook Markdown cells match the code cells; wider pages (#29).
- Tutorial 03 installs MLAI-Base-schemas `v3.0.0rc1` and links SCENE_MouseAR `v0.1.0rc1` (#23).
- README and installation docs: links to the published docs, install from `main` or a tag (#12).

### Fixed

- The row stamps' `hash_version` is declared as `int16`, a DataJoint core type, so DataJoint no longer warns (#21).

The `video` and `dlc` tables may still change before a stable release.

## 0.0.1

- First version, migrated from Base-schemas: the shared `scene`, `mouse` and `provenance` schemas, the ingestion
  helpers, and tutorials 01 and 02 (#1).
