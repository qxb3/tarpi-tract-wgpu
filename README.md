# tarpi-tract-wgpu

Temporary fork of [`tract-wgpu`](https://crates.io/crates/tract-wgpu) `0.23.12`
for [tarpi](https://github.com/qxb3/tarpi), published on crates.io as
`tarpi-tract-wgpu` until the fix lands upstream.

## Fix

On `target_os = "android"`, `wgpu` is built with `default-features = false`
and only `std`, `vulkan`, `wgsl` (plus the original wasm sync feature). The
normal default features otherwise include GLES, which links `libandroid.so`
and eagerly initializes EGL/GLES before wgpu reaches Vulkan. That aborts in
headless Android/Termux environments before the Vulkan backend can start.

Non-Android targets keep the upstream `wgpu` feature set.

## Using it

```toml
[dependencies]
tract-wgpu = { package = "tarpi-tract-wgpu", version = "=0.23.12", optional = true }
```

The library target is still named `tract_wgpu`, so Rust imports do not change.

## Upstream

Upstream source for this release is the `tract-wgpu` crate inside
[`sonos/tract`](https://github.com/sonos/tract) at tag `v0.23.12` (crate
directory `wgpu`). The only source change is the target-specific `wgpu`
dependency block in `Cargo.toml` plus this package rename/README. Once the
change is accepted upstream and a matching release is published, tarpi should
switch back to the upstream `tract-wgpu` crate and this fork can be retired.
