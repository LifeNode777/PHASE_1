# Module G · G-v2 RC1 handoff

[Issue #4](https://github.com/LifeNode777/PHASE_1/issues/4) · [Original RC1 ZIP](./G_v2_RC1_transfer_package.zip) · [September record](https://github.com/LifeNode777/PHASE_1/blob/fcb3277ec248c9cf6189a9fd2535747fce5c04c9/MODULE_G_Zero-Build/sim/wo_v1/METHODS_NOTES.md#g-v2-rc1-transfer-package-record)

Can a new reviewer reproduce the December 11, 2026 run without the original chat? The previous run used the owner's saved September archive. This note makes the same three synthetic checks available for independent review. The expected results are visible below.

## Which files to use

Download these two files into an empty directory using GitHub's **Download raw file** button. Keep the ZIP intact.

| Input | Provenance |
| --- | --- |
| [G_v2_RC1_transfer_package.zip](./G_v2_RC1_transfer_package.zip) | Original September 18 transfer archive, 14,219 bytes. The three Python files match the individual SHA-256 values in the September record. The originating Git commit for RC1 is unverified. |
| [config.py](https://github.com/LifeNode777/PHASE_1/blob/62a3e60636a24ab2fadcc848c6ff97f1147af7b7/MODULE_G_Zero-Build/sim/wo_v1/scripts/config.py) | The only additional project file used. Commit `62a3e60` identifies the v1 snapshot used for this configuration. |

**Correction, December 12, 2026.** The September note at `fcb3277` recorded 65 hex characters for the ZIP. The SHA-256 computed directly from the archived bytes is

```text
148ea2159506983210368d183b2f78f2e0d519769a45a0c985df6e9151ffea43
```

## Expected observations

| Check | December 11 output | Frozen reference | Verdict |
| --- | ---: | ---: | --- |
| 2D angular structure and p-sweep | 12 matches | 12 comparisons | PASS |
| 6D coordinate compression, A | 1.116029 | 1.118495 | FAIL |
| 6D coordinate compression, B | 2.935498 | 2.934295 | FAIL |
| Convergence | 25 matches | 25 comparisons | PASS |

A matching rerun prints `[True, False, True]` and exits with status **1**. Check both 6D pairs to six decimals. An exit code alone cannot establish that the same failure recurred. The 6D verdict remains FAIL even when the handoff succeeds.

## Run the three checks

Use a fresh directory with the two downloads. The December run used Python 3.12.16, NumPy 2.3.5 and SciPy 1.17.0. The September v1 requirements pinned NumPy 1.26.4 and SciPy 1.14.1. For the December comparison, use the commands below in a POSIX shell.

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install numpy==2.3.5 scipy==1.17.0
```

The following command verifies both downloads and loads the modules from a temporary directory. It keeps the frozen references intact and leaves the v1 checkout untouched.

```bash
.venv/bin/python -I -B - <<'PY'
from hashlib import sha256
from io import BytesIO
from pathlib import Path
from tempfile import TemporaryDirectory
from zipfile import ZipFile
import sys

def checked(name, digest):
    data = Path(name).read_bytes()
    if sha256(data).hexdigest() != digest:
        print("SHA-256 mismatch for", name, file=sys.stderr)
        raise SystemExit(2)
    return data

rc1 = checked("G_v2_RC1_transfer_package.zip",
              "148ea2159506983210368d183b2f78f2e0d519769a45a0c985df6e9151ffea43")
cfg = checked("config.py",
              "9a38422d28e59bb978d90deb76bb6fbd4d5c73d9eae0f164bb347d4f6e4b7562")

with TemporaryDirectory() as tmp, ZipFile(BytesIO(rc1)) as archive:
    Path(tmp, "config.py").write_bytes(cfg)
    for name in ("metrology_g_v2.py", "test_g_v2.py"):
        Path(tmp, name).write_bytes(archive.read(name))
    sys.path.insert(0, tmp)
    import numpy, scipy
    import metrology_g_v2 as m
    import test_g_v2 as t
    print(sys.version, numpy.__version__, scipy.__version__)
    results = [t.test_2d(m), t.test_6d(m), t.test_convergence(m)]
    print("RESULTS 2D 6D CONVERGENCE", results)
    raise SystemExit(0 if all(results) else 1)
PY
```

## What remains open

The cause of the 6D discrepancy is unresolved. The RC1 manifest flags missing details about the original 6D evaluation directions. A next step is to recover the original directions or their generation procedure and compare them with `test_6d` while keeping both reference values fixed. This exercise covers only the three synthetic checks. TEST ZERO, the full pipeline and real data are outside its scope.

Please reply in [issue #4](https://github.com/LifeNode777/PHASE_1/issues/4) with your environment, both measured 6D values, the other two verdicts and where you would resume. If you got stuck, the first missing step is useful evidence too.
