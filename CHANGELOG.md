# Changelog

All notable changes to this project will be documented in this file.

## [0.1.3] - 2026-12-25

### Documentation

- README: one install section pointing at the current version, and a version history.

## [0.1.2] - 2026-12-25

### Documentation

- README: install instructions, the latest version, and a version history.

## [0.1.1]

### Fixed
- `CapabilityStore` is exported from the crate root, as the README and API table already said.
- README protocol example no longer moves a value it uses again.

## [0.1.0] - 2025-01-01

### Added
- Capability type: agent capabilities as category objects
- AgentCategory: symmetric monoidal category with tensor products
- Protocol: morphisms between capabilities
- Composition: functor and natural transformation support
- AgentFunctor: mapping between agent architectures
- Tutorial example (`cargo run --example tutorial`)
