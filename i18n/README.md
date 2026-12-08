# Entropy i18n catalogs

`en.toml` is the source catalog. Other languages must keep the same keys and the same placeholder names.

Current catalogs: `en.toml` (source), `ru.toml` (Russian), `zh.toml` (Simplified Chinese).

Supported value format is intentionally simple for now:

```toml
[section]
key = "Text with {placeholder}"
raw_key = 'Literal text with \\ or " characters'
```

Use double-quoted strings by default. Escape `\\n`, `\\"`, and `\\\\` when needed. Single-quoted literal strings are also supported for values that should be read without escape processing.

Run this before committing translation catalog changes:

```bash
python3 scripts/check_i18n.py
```

The checker verifies:

- every language has all keys from `en.toml`
- no language has extra stale keys
- placeholders such as `{layer}` and `{name}` match English
- Rust catalog references point to existing `en.toml` keys
- old `legacy_*` catalog sections are not reintroduced
- dynamic `tr_text(...)` strings stay in catalogs instead of Rust match arms

## Adding a language

A new `.toml` alone does not surface in the UI: `Language` in `src/i18n.rs` names
every catalog it can load. Adding one means a variant in `Language`, an entry in
`Language::ALL` (which sizes `[Language; N]`), a `native_name`, a catalog static
plus the `include_str!`, a `tr_catalog`/`tr_catalog_string` arm, and a locale
prefix in `language_from_locale_tag`.

Two things are easy to miss:

- `tr_text` only walks the catalog for non-English languages. Its gate must
  include the new variant, or dynamic status strings silently stay English.
- egui's bundled fonts have no CJK glyphs, so a Chinese UI renders tofu boxes
  without a CJK face in the `main.rs` fallback chain. `assets/NotoSansSC-Regular.otf`
  is a subset of Noto Sans CJK SC (SIL OFL 1.1, see `assets/NotoSansSC-LICENSE.txt`)
  cut down to the characters `zh.toml` uses. Regenerate it after large catalog
  additions:

  ```bash
  python3 -m fontTools.subset NotoSansCJKsc-Regular.otf \
    --text-file=<characters used by zh.toml> \
    --layout-features='' --no-hinting --desubroutinize --drop-tables+=DSIG \
    --output-file=assets/NotoSansSC-Regular.otf
  ```

  `src/i18n.rs` keeps a test that lays out Chinese text with the same font stack
  `main.rs` installs, so a missing face fails the suite instead of shipping boxes.
