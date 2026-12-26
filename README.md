# Task 2: CI Failure Triage: Bugs or Flaky Tests

## 1. Consolidated Results Table
Generated from the JUnit XML runs in the task archive (`junit_results.csv`, 9,237 rows across 78 parsed runs; duplicate `run-0663 (1).xml` excluded, malformed `run-0656.xml` noted).

## 2. Top 10 Failing Tests
| Rank | Test ID | Total Red | Failed | Error | Representative Message |
| --- | --- | --- | --- | --- | --- |
| 1 | `tests.test_reports.ReportTest::test_daily_report_header_uses_ist_date` | 23 | 21 | 2 | `'17 Nov 2026' not found in 'Sahyatri daily sales report - 16 Nov 2026'` |
| 2 | `tests.test_search.SearchFilterTest::test_sleeper_filter_excludes_seater` | 22 | 21 | 1 | `OSError: [Errno 28] No space left on device` (plus filter failures) |
| 3 | `tests.test_refunds.RefundGstTest::test_gst_refunded_on_full_cancellation` | 14 | 12 | 2 | `9501 != 9500` (GST paise rounding mismatch) |
| 4 | `tests.test_search.SearchPerfTest::test_search_100_routes_under_2s` | 14 | 13 | 1 | `search over 100 routes took 2.02s (limit 2.0s)` |
| 5 | `tests.test_export.ExportTest::test_export_file_path_in_report` | 13 | 11 | 2 | Windows backslash vs. POSIX forward-slash path mismatch |
| 6 | `tests.test_holds.HoldTest::test_hold_expires_after_ttl` | 11 | 9 | 2 | Hold did not expire after `0.5s` TTL |
| 7 | `tests.test_notifications.SmsSandboxTest::test_send_booking_sms_via_sandbox` | 11 | 0 | 11 | `ConnectionResetError: [Errno 104] Connection reset by peer` |
| 8 | `tests.test_seatmap.SeatmapDefaultTest::test_default_sleeper_layout_has_36_bookable_berths` | 9 | 8 | 1 | `35 != 36` bookable berths |
| 9 | `tests.test_pnr.PnrTest::test_2000_pnrs_are_unique` | 4 | 4 | 0 | `1999 != 2000` (duplicate PNR `'AD7X2'`) |
| 10 | `tests.test_refunds.RefundGstTest::test_gst_zero_when_charge_full` | 3 | 0 | 3 | `OSError: [Errno 28] No space left on device` on `/tmp/pytest-of-ci/...` |

## 3. Triage of Five Tests
* **`tests.test_search.SearchFilterTest::test_sleeper_filter_excludes_seater` — Real Bug (Regression):** 22 red vs. 55 passed overall, with 0 passes across subsequent commits `75193b6`, `db74964`, `98c8b31`, `2696a18`, `1f2b02a`, `04425c4`, and `5d81c0e`.
* **`tests.test_export.ExportTest::test_export_file_path_in_report` — Environment / OS Bug:** 11 of 13 red results occurred on `ci-win-01` (2 on `ci-lin-02`), reflecting backslash vs. forward-slash assertions.
* **`tests.test_reports.ReportTest::test_daily_report_header_uses_ist_date` — Flaky (Clock / Timezone Boundary):** 54 passed vs. 23 red across all four runners, including mixed results on identical commits such as `190abfe` (2 red, 2 passed) and `5d81c0e` (2 red, 2 passed).
* **`tests.test_holds.HoldTest::test_hold_expires_after_ttl` — Flaky (Timing / TTL):** 66 passed vs. 11 red with mixed outcomes on the same commits (e.g., `9439c07` with 2 red and 2 passed; `190abfe` with 1 red and 3 passed).
* **`tests.test_notifications.SmsSandboxTest::test_send_booking_sms_via_sandbox` — Flaky / External Dependency:** 66 passed vs. 11 errors (0 failures), all `ConnectionResetError` from the sandbox across multiple commits and runners.

## 4. Runner Health (`ci_runs.csv`)
| Runner | OS | Failed / Total Runs | Run Fail Rate | Test-Case Red Rate |
| --- | --- | --- | --- | --- |
| `ci-win-01` | windows | 12 / 13 | 92.3% | 2.08% |
| `ci-lin-01` | linux | 24 / 29 | 82.8% | 1.16% |
| `ci-lin-03` | linux | 13 / 17 | 76.5% | 0.93% |
| `ci-lin-02` | linux | 16 / 21 | 76.2% | 8.25% |

`ci-lin-02` has the highest test-case red rate (8.25%, 198 red cases) due to `ENOSPC` disk exhaustion under `/tmp/pytest-of-ci/...`, while `ci-win-01` has the highest run-level failure rate (92.3%).

## 5. Bug Report
* **Title:** Sleeper filter fails to exclude seater buses after merging sleeper and semi-sleeper filters
* **Starting Commit:** `75193b6` (`search: merge sleeper and semi-sleeper filters`, `sahyatri/search/filters.py`)
* **What Fails:** `tests.test_search.SearchFilterTest::test_sleeper_filter_excludes_seater`
* **How to Reproduce:** Check out `75193b6` (or `5d81c0e`) and run `pytest tests/test_search.py -k test_sleeper_filter_excludes_seater`, or review JUnit XML failures from `2026-12-01` onward.

## 6. Note to the Team
Repair the sleeper-filter regression introduced in commit `75193b6` first because it consistently breaks `test_sleeper_filter_excludes_seater` on subsequent builds. In parallel, free disk space and harden `/tmp` cleanup on `ci-lin-02` to stop `ENOSPC` errors, and normalize path assertions in `test_export_file_path_in_report` for `ci-win-01`. Nobody can trust `test_daily_report_header_uses_ist_date` right now because it flips between pass and fail across every runner on identical commits. `test_hold_expires_after_ttl` is also unreliable due to TTL timing variance on repeated runs of the same commit. `SmsSandboxTest::test_send_booking_sms_via_sandbox` cannot be trusted as a merge gate either because external `ConnectionResetError` drops cause errors independent of code changes. Finally, remove the duplicate `run-0663 (1).xml` file and fix the truncated `run-0656.xml` artifact so CI dashboards reflect real health.
