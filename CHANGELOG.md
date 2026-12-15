# Changelog

What changed in hash-lite, newest first.

## 1.1.0 - 2026-12-15

- **Much smaller install.** The `mcp` package is now an optional extra: `pip install "tidy-hash-lite[mcp]"`. The basic install no longer pulls in about 30 MB of MCP code. The MCP server works the same when the extra is installed. Without it, `hash-lite-mcp` prints what to install and stops.
- MCP app setups now start the server with `uvx --from "tidy-hash-lite[mcp]" hash-lite-mcp`. The old short command `uvx tidy-hash-lite mcp` prints the install hint instead of starting.

## 1.0.3 - 2026-12-02

- Links now point to tidybytetools.com. The package is also listed in the MCP Registry as `com.tidybytetools/hash-lite`, under our own domain. No code changes.

## 1.0.2 - 2026-12-02

- MCP Registry listing: plainer description, an icon, and links to the hosted paid version ([Apify](https://apify.com/tidybytetools/hash-checksum?ref=mcp-registry), [API.market](https://api.market/store/tidy-byte-tools/tidy-byte-tools-api)). No code changes.

## 1.0.1 - 2026-11-17

- The package is now named `tidy-hash-lite` on PyPI, because PyPI did not allow `hash-lite`. The Python module and the `hash-lite` command keep their names. A `tidy-hash-lite` command was added so `uvx tidy-hash-lite` works.
- Shorter MCP Registry description.

## 1.0.0 - 2026-11-10

- First release.
- Hashes text (as UTF-8) or local file bytes with SHA-256, SHA-1, MD5 and optional SHA-512. Hex and Base64 are included by default.
- `--algorithms` picks which hashes to compute. `--no-base64` turns off the Base64 forms.
- `--json` gives one clean object for scripts and AI agents. `--quiet` hides the tip line.
- A free MCP server with two read-only tools: `hash_text` and `hash_file`.
- Needs Python 3.10 or newer.
