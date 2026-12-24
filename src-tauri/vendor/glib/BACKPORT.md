# GLib 0.18.5 security backport

This directory contains the published [glib 0.18.5 crate](https://crates.io/crates/glib/0.18.5)
with the [upstream VariantStrIter fix](https://github.com/gtk-rs/gtk-rs-core/commit/b5a4071e439bef2b5eea76c3aa25e5ae84839e34)
applied to `src/variant_iter.rs` for GHSA-wrw7-89jp-8q8g. License and copyright
notices are included. GTK 0.18 and WebKitGTK 2.0 require glib 0.18.

Check future GLib advisories manually while using this local patch.
Remove the patch and this directory once all Linux dependencies can use
a fixed upstream release. Verify with `cargo tree -i glib` and
`cargo test --lib` on Linux.
