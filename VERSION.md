# JPL Moshier Ephemeris Python Version Tracking

**Last verified**: December 4, 2026 (package 2.1.0; bundled native runtimes from native commit `725c845c00f4f2540c28d47ab52b7dce7966f933`; `jme_version()` returns `2.1.0`)

## Current Package State

| Attribute | Value |
| --- | --- |
| Python package | `jmeph-ffi` |
| Package version | `2.1.0` |
| Python requirement | `>=3.10` |
| Binding model | Pure Python `ctypes` runtime FFI |
| Native API target | `226` public `jme_*` functions |
| Native constant target | `485` public `JME_*` constants, plus 2 header include guards |
| Native source tree | `jpl-ephemeris` |
| Native source commit | `0072424f13bad50e5ede1627561326f992410def` |
| Runtime binary source | `jpl-moshier-ephemeris-php` prebuilt libs |
| License | `MIT AND CeCILL-B` (project code MIT; bundled CALCEPH CeCILL-B; see `THIRD_PARTY_NOTICES.md`) |
| Binding contract | Lossless raw I/O; native argument order, types, buffers, and return values preserved |

## Bundled Runtime Files

| Platform | JME | CALCEPH |
| --- | --- | --- |
| Linux x64 | `libjme.so` | `libcalceph.so` |
| Linux ARM64 | `libjme.so` | `libcalceph.so` |
| macOS x64 | `libjme.dylib` | `libcalceph.dylib` |
| macOS ARM64 | `libjme.dylib` | `libcalceph.dylib` |
| Windows x64 | `jme.dll` | `calceph.dll` |

## Verification Targets

- `226/226` ctypes signatures generated from native headers and API inventory
- `485` public `JME_*` constants plus the two header include guards, generated from native headers
- runtime loader covers both JME and CALCEPH
- wheel/source package includes bundled runtime directories

## Update Workflow

```bash
python scripts/fetch_prebuilt.py
JME_SOURCE_PATH=/path/to/jpl-ephemeris- php scripts/generate_bindings.php
python -m ruff check .
python -m ruff format . --check
python -m pyright
python -m pytest
python -m build
python -m twine check dist/*
```
