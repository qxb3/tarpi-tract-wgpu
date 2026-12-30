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

## Updating the fork / preserving the fix

To update to a newer upstream `tract-wgpu`, start from the new crates.io
package contents (its normalized `Cargo.toml` is needed because the crate lives
inside a larger workspace), then re-apply the fork changes:

1. Keep the package name `tarpi-tract-wgpu`, the `tract_wgpu` lib name, the
   `README.md` file inclusion, and the repository/description fields.
2. In `Cargo.toml`, replace the unconditional `[dependencies.wgpu]` block with:
   - `cfg(not(target_os = "android"))`: upstream default `wgpu` features plus
     `fragile-send-sync-non-atomic-wasm`.
   - `cfg(target_os = "android")`: `default-features = false` and only
     `fragile-send-sync-non-atomic-wasm`, `std`, `vulkan`, `wgsl`.
3. Never blindly copy an upstream `Cargo.toml` over the fork's manifest: that
   drops the Vulkan-only Android block and reintroduces EGL/GLES startup on
   Termux.
4. Verify on Linux and Android:
   - `cargo test --locked`
   - `cargo tree --target armv7-linux-androideabi -e features -i wgpu` shows
     only `std`, `vulkan`, `wgsl`, and the wasm sync feature (no `gles`).
   - Cross-build tarpi for Android and run the Termux LocalOnnx GPU check.
5. Bump the crate version with the upstream version, publish
   `tarpi-tract-wgpu`, and update tarpi's dependency version.

For the upstream PR, preserve the same target-specific `wgpu` block in
`wgpu/Cargo.toml` and do not include the package rename/README-only fork
changes.
