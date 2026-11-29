# HoriPort Converter

A local-first browser tool for repackaging legacy Horizon `.hnmod` native bundles into the modern native `.hmod` project layout.

## What it does

- Reads a legacy `.hnmod` ZIP in the browser.
- Validates archive paths, required manifests, revision pins and Rust source files.
- Converts `[[module]]` and `[[injection]]` table headers to `[[native.module]]` and `[[native.mixin]]`.
- Creates `horizon-mod.toml`, `Cargo.toml`, `src/lib.rs`, and `src/native/*.rs`.
- Preserves the source files and available `NOTICE.md`.
- Exports a `.hmod` ZIP and a migration report.

## Important limitation

This is a package-layout migration, not an automatic rewrite of Rust APIs or injection targets. It does not compile the mod, verify that targets still exist, or guarantee eligibility for Starling's native build service. Mixins may require a supported whole-game build route. Inspect and trust native source before building.

## Privacy

The selected archive is processed in the browser. It is not uploaded to this website.

## Deploy

Static files can be deployed directly to Vercel. No server or environment variables are required.
