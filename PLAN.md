# Plan

| Order | Task | Depends on | Verification |
|---|---|---|---|
| 1 | Document the current measurement behavior. | — | Match `SPEC.md` to `internet_speedtest.py`. |
| 2 | Recheck offline behavior when the script changes. | — | Run `python -m unittest discover -s tests -v`. |
| 3 | Optionally validate the real measurement with permission. | 2 | Compare the console output and actual server response; record conditions. |

Independent: 1 and 2. No feature expansion is scheduled.
