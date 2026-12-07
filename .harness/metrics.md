# Harness metrics (weekly line appended by the harness-improve routine)

| week | merged PRs | avg changed lines/PR | gate firings (rule:count) | critic blocking/PR | CI failure rate | regressions | time-to-green (median) |
|---|---|---|---|---|---|---|---|
| 2026-W40 (to 2026-10-02) | 3 | 558 | none counted (4 probe events, `"probe":true`, are skipped: stop-gate/check.sh-failed, block-danger/git-discard-all, pre-push-guard/deleted-test-file and assertion-decrease) | – | 11% (1 of 9 completed runs; 1 cancelled run not counted) | 0 | – |
| 2026-W40 (2026-10-02 to 2026-10-04) | 1 | 3122 (#4, gross; events.jsonl not excluded) | none counted (no non-probe events) | – | 6% (1 of 18 completed runs; 1 cancelled run not counted) | 0 | – |
| 2026-W49 (2026-11-30 to 2026-12-07) | 0 | – | none (no events published since 2026-10-02; none in the last 30 days) | – | 14% (1 of 7 completed runs: the itest job of CI on harness/promote-metrics-20261130, a single failure; the in-progress scheduled run is not counted) | 0 | – |
