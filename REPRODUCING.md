# Reproducing the ISM typewriter

Standalone org tree. For local CAD generation, pin shared deps next to this checkout:

- `ism-kicad-library` @ `03ef1296e7b5082cb1ba091fed146666599f1cbb` → symlink as `common/` (and `.deps/common` → `library` when mirroring CI)
- `ism-hardware-build-tools` @ `c3c0c61636a2f96c0ee50e68ff98bfe933381b8f` → expose as `scripts/` (keep/copy `scripts/build_typewriter.py` into that tree)
- `ism-cad-verifier` @ `69b12c03051669784ef25d67d9bab177906ffdce` → expose as `tools/` for `cad_verify.py`

Then from the repo root:

```bash
python3 scripts/build_typewriter.py
cd shell && ./export.sh
```
