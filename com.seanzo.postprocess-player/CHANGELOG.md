# Changelog

All notable changes to this package are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.0] - Unreleased

### Added
- Initial package scaffold: manifest, runtime assembly definition, folder structure.

### Fixed
- `EffectPlayer` tracks parameters by reference. Two parameters with the same value no longer count as a duplicate binding, and a second `Play` during an effect no longer captures a half-animated value as the neutral.
