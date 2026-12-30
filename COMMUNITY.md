# Community AppImage 0.7.0-1 — 2026-12-30

Unofficial build by rgnldo. See README and LICENSE. Kelowa is distributed
under GPL-3.0-or-later, without warranty. Third-party components retain
their own terms. Report packaging problems to rgnldo/kelowa-appimages.

Build on Ubuntu 22.04 x86_64 with Rust 1.95 and the development packages
listed in the original CI workflow. Run `cargo build --locked --release
--bin kelowa`. Cargo.lock pins dependencies; their original .crate sources
are supplied in the release source bundle under cargo-cache. Copy these
into the corresponding Cargo registry cache after initializing its index.

For the community packaging, use the `AppDir` supplied in that bundle.
It contains the launcher, artwork, desktop metadata and notices. Copy
`target/release/kelowa` to `AppDir/usr/bin/kelowa`. Place the supplied
AppImage runtime (type2-runtime 20251108) in `AppDir/usr/lib/kelowa/runtime`.
To replace the runtime or relink libfuse, follow type2-runtime/BUILD.md
and its scripts with the enclosed sources and patches, then substitute
the rebuilt runtime in both places. Run:

```sh
mksquashfs AppDir payload.sqfs -noappend -comp zstd
cat AppDir/usr/lib/kelowa/runtime payload.sqfs > Kelowa.AppImage
chmod +x Kelowa.AppImage
```
