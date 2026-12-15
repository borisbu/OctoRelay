# Vendored CI dependencies

## `lg.zip`

- Source: <https://abyz.me.uk/lg/lg.zip>
- Upstream instructions: <https://abyz.me.uk/lg/download.html>
- Upstream `Last-Modified`: Wed, 03 May 2023 16:56:56 GMT
- Retrieved: 2026-12-15
- Size: 2739152 bytes
- SHA-256: `bb31c6031b632911a4cbbd1d47ea326f1249b9f9efe1504eca83d1e0ef0394af`
- License: Unlicense/public domain (see `lg/UNLICENCE` and `lg/PY_LGPIO/LICENSE` in the archive)

This copy is used by CI to build `liblgpio.so` for Python 3.13 jobs without
repeatedly downloading the same archive from the upstream site.

To refresh it:

1. Download the archive from the source URL above.
2. Verify its checksum and inspect any upstream changes.
3. Replace `lg.zip`.
4. Update the metadata above and the checksum comment in `.github/workflows/CI.yaml`.
