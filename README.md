# `bevy_spatialgrid2d`

[![License](https://img.shields.io/badge/license-MIT%2FApache-blue.svg)](https://github.com/Katsutoshii/bevy_spatialgrid2d#license)
[![Crates.io](https://img.shields.io/crates/v/bevy_spatialgrid2d.svg)](https://crates.io/crates/bevy_spatialgrid2d)
[![Docs](https://docs.rs/bevy_spatialgrid2d/badge.svg)](https://docs.rs/bevy_spatialgrid2d/latest/bevy_spatialgrid2d/)


Spatial grid for faster nearest neighbor queries for the Bevy Engine.

## Examples

```
cargo run --example boids
```

## Bevy support table

| bevy | bevy_spatialgrid2d |
| ---- | ------------------ |
| 0.20 | 0.20.0             |
| 0.19 | 0.19.1             |
| 0.18 | 0.18.0             |

## Benchmarks

```
cargo bench --bench neighbors
```