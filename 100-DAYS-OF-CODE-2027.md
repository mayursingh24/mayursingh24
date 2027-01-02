# 100 Days of Code Challenge (2027) — Contribution Tracker

Maintained by Mayur Singh (`mayursingh24`) to track 100 consecutive days of meaningful, verified engineering contributions across personal projects and active open-source repositories.

- **Challenge Start:** 2027-01-01
- **Progress:** 2 / 100 days completed
- **Rules:** Real bug fixes, security hardening, feature work, tests, refactors, performance, and genuine documentation — never empty commits or artificial edits.

---

## Summary Table

| Day | Date | Repository | Category | Summary | Commit | PR |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2027-01-01 | [mayursingh24/MediLens-AI](https://github.com/mayursingh24/MediLens-AI) | Security Fix / Bug Fix / Testing | Fixed cross-tenant IDOR in medication dose logging, open redirects, rate-limiter memory leak, exception leakage, and path-traversal prefix bypass; added 18 tests (48/48 passing) | `3fbae55` | [#1](https://github.com/mayursingh24/MediLens-AI/pull/1) (Merged) |
| 1 | 2027-01-01 | [mayursingh24/MediLens-AI](https://github.com/mayursingh24/MediLens-AI) | Bug Fix / Safety Refactor / Testing | Unified frequency parsing in stdlib `frequency_parser.py`; fixed QID down-scheduling, substring false positives, PRN/EOD/conditional leaks, slash-fraction (`1/2-0-1/2`) misparse, and evening/fractional `display_frequency`; added 86 unit tests + 4 regression tests | `6fe2554` | [#2](https://github.com/mayursingh24/MediLens-AI/pull/2) (Merged) |
| 2 | 2027-01-02 | [mayursingh24/MyDukaan](https://github.com/mayursingh24/MyDukaan) | Refactor / Bug Fix / Testing / CI | Extracted shared `api/_gemini-core.js` for Vercel & Netlify serverless handlers, eliminated drift, fixed HTTP 200 error masking, GST `null`/`""` -> `0%` bug, hallucinated `matchedProductId`, invalid-action fallthrough, JSON body/timer bugs; added 20 `node:test` tests + GitHub Actions CI | `ce6576c` | [#2](https://github.com/mayursingh24/MyDukaan/pull/2) (Open) |

---

## Daily Log

### Day 1 / 100 — 2027-01-01

- **Day Number:** 1
- **Date:** 2027-01-01 (IST / UTC)
- **Repository Name:** `mayursingh24/MediLens-AI`
- **Repository URL:** https://github.com/mayursingh24/MediLens-AI
- **Branch:** `fix/security-and-adherence-integrity`
- **Technology Used:** Python 3.12, Flask, SQLAlchemy, pytest
- **Contribution Category:** Security Fix / Bug Fix / Unit & Integration Testing
- **Problem Identified:**
  1. `record_medication_action()` and `POST /schedule/log` queried `Schedule` and `MedicationLog` without enforcing `user_id` ownership, allowing any authenticated user to overwrite another patient's dose log (IDOR).
  2. `schedule_routes.py` did not validate `filter_profile_id` ownership, crashed with HTTP 500 on non-numeric `schedule_id`, accepted invalid times like `99:99` in `edit_time`, and leaked raw exception strings to clients.
  3. `login_required` stored the full `request.url` in `session["next_url"]` (breaking relative-path redirect checks), while `auth_routes.py` checked only `next_url.startswith("/")` (allowing protocol-relative `//` open redirects) and flashed raw exception text on login/register errors.
  4. `_RATE_LIMITS` in `app/utils/security.py` never evicted expired IP entries, creating unbounded memory growth.
  5. `get_safe_file_path()` used `str.startswith()` for directory containment (vulnerable to sibling-directory prefix bypass) and did not reject null bytes (`\x00`).
- **Changes Implemented:**
  - Enforced `user_id` ownership in `record_medication_action()` and `MedicationLog` lookup; validated adherence actions against `{"taken", "skipped", "snoozed", "missed"}`; allowed clearing notes with `""`; rejected `days < 1` in `calculate_adherence_metrics()`.
  - Hardened `schedule_routes.py`: validated `profile_id` against owned profiles, safely parsed `schedule_id` (HTTP 400 on invalid input), returned HTTP 404/400/500 with safe non-leaking messages, and enforced 24-hour `HH:MM` regex (`00:00`–`23:59`).
  - Added `is_safe_redirect_url()` and `_prune_rate_limits()` in `app/utils/security.py`; stored local relative `next_url` paths in `login_required`.
  - Validated `next_url` with `is_safe_redirect_url()` on login and replaced raw `str(e)` flash messages in `register()`/`login()` with generic error messages (keeping server-side logging).
  - Rejected `\x00` and replaced `str.startswith()` with `Path.is_relative_to()` in `get_safe_file_path()`.
  - Added 18 new unit and integration tests across `tests/test_security.py`, `tests/test_auth.py`, and `tests/test_schedule.py`.
- **Files Modified:**
  - `app/routes/auth_routes.py`
  - `app/routes/schedule_routes.py`
  - `app/services/medication/adherence_service.py`
  - `app/utils/file_handler.py`
  - `app/utils/security.py`
  - `tests/test_auth.py`
  - `tests/test_schedule.py`
  - `tests/test_security.py`
- **Tests Performed:**
  - Isolated Python 3.12 virtualenv (`Flask`, `Flask-SQLAlchemy`, `Flask-Migrate`, `Flask-CORS`, `PyMySQL`, `python-dotenv`, `Werkzeug`, `requests`, `pytest`, `cryptography`, `Pillow`, `pdf2image`, `pytesseract`, `opencv-python-headless`, `google-genai`):
  - `PYTHONPATH=. /tmp/medilens-venv/bin/pytest -v tests` -> **48 passed, 0 failed** (30 existing + 18 new tests, 0 new warnings).
- **Commit Hash:** `3fbae55` (`3fbae5579a0dc2e54b33fc25ea9ea41ff2c1abdc`), merged via `11efc46`
- **Pull Request URL:** https://github.com/mayursingh24/MediLens-AI/pull/1 (Merged)

### Day 1b / 100 — 2027-01-01 (Frequency Parser Safety Refactor)

- **Day Number:** 1 (second merged contribution)
- **Date:** 2027-01-01 (IST / UTC)
- **Repository Name:** `mayursingh24/MediLens-AI`
- **Repository URL:** https://github.com/mayursingh24/MediLens-AI
- **Branch:** `fix/frequency-parser-safety` (merged & deleted)
- **Technology Used:** Python 3.12, Regex, pytest
- **Contribution Category:** Bug Fix / Safety Refactor / Unit Testing
- **Problem Identified:**
  1. `app/services/medication/schedule_service.py` checked `"1-1-1"` before `"1-1-1-1"`, silently down-scheduling QID (4x/day) prescriptions to TDS (3x/day) and dropping the evening dose.
  2. Space-stripped substring matching (`"od" in freq`, `"hs" in freq`, `"0-0-1" in freq`, `"1-0-1" in freq`) caused false-positive schedules on prose (`"after food"` -> morning, `"for 3 months"` -> night), truncated 4-part patterns (`"1-0-0-1"` -> night only; `"1-0-1-0"` -> morning + night), and dropped `"1-1-0"`, `"0-1-1"`, and `"0-0-1-0"`.
  3. `app/utils/json_parser.py` duplicated regex frequency parsing and allowed calendar dates (`"2026-10-01"`), 5-part strings (`"1-0-1-0-1"`), PRN/SOS text, `EOD` / `every other day`, conditional symptom triggers (`"1-0-1 if fever"`), and non-daily regimens (`"twice weekly"`) to match daily circadian slots.
  4. Slash-fraction edge case: `"1/2-0-1/2"` could partially match `"2-0-1"` unless `/` is excluded from numeric boundaries.
  5. `Medicine.display_frequency` in `app/models/medicine.py` omitted `effective_evening` and truncated fractional doses with `int(...)` (rendering `(0, 0, 1, 0)` and `(0.5, 0, 0, 0.5)` as `"0-0-0"`).
- **Changes Implemented:**
  - Created stdlib-only `app/utils/frequency_parser.py` with `parse_frequency_pattern`, `parse_explicit_slots_from_frequency`, `format_slot_frequency`, and `format_dose_number`.
  - Refactored `app/utils/json_parser.py` and `app/services/medication/schedule_service.py` to delegate to the shared parser.
  - Updated `Medicine.display_frequency` in `app/models/medicine.py` to preserve evening (`M-A-E-N` when evening > 0) and fractional doses.
  - Added 86 parametrized unit tests in `tests/test_frequency_parser.py` and 4 regression tests in `tests/test_schedule.py` (rebased cleanly onto PR #1 keeping all tests).
- **Files Modified / Added:**
  - `app/utils/frequency_parser.py` (added)
  - `app/utils/json_parser.py` (modified)
  - `app/services/medication/schedule_service.py` (modified)
  - `app/models/medicine.py` (modified)
  - `tests/test_frequency_parser.py` (added)
  - `tests/test_schedule.py` (modified)
- **Tests Performed:**
  - `pytest tests/test_frequency_parser.py -q` -> **86 passed in 0.14s** (post-rebase).
  - `python3 -m py_compile` on all 6 touched files -> **OK**.
  - `ruff check --select F,B` on `app/utils/frequency_parser.py` and `tests/test_frequency_parser.py` -> **All checks passed**.
  - Scratch in-memory stub smoke tests verifying `json_parser.parse_and_validate_gemini_prescription` and `schedule_service.generate_schedules_for_medicine` -> **passed**.
- **Commit Hash:** `6fe2554` (squash-merged PR #2)
- **Pull Request URL:** https://github.com/mayursingh24/MediLens-AI/pull/2 (Merged)

### Day 2 / 100 — 2027-01-02

- **Day Number:** 2
- **Date:** 2027-01-02 (IST / UTC)
- **Repository Name:** `mayursingh24/MyDukaan`
- **Repository URL:** https://github.com/mayursingh24/MyDukaan
- **Branch:** `refactor/shared-gemini-core`
- **Technology Used:** JavaScript (CommonJS), Node.js 22 (`node:test`, `node:assert/strict`), Vercel & Netlify Serverless Functions, Gemini Interactions REST API (`v1beta/interactions`), GitHub Actions CI
- **Contribution Category:** Architecture Refactor / Bug Fix / Unit & Integration Testing / CI
- **Problem Identified:**
  1. `api/gemini.js` (741 lines) and `netlify/functions/gemini.js` (686 lines) were copy-pasted mirrors that had drifted: Netlify was missing `voiceSchema` (`response_format`) on `parseVoiceCart`, pack-weight prompt instructions, `raw` snippet on `422` invoice failures, and `authError`/`status`/`attempts` metadata on `predictRestock`/`parseVoiceCart` failures.
  2. When Gemini returned HTTP `200` with `status: "failed"` or empty text, `executeInteraction()` computed `lastStatus = response.status` (`200`), causing the proxy to return HTTP `200` with `{ error: "Gemini API returned HTTP 200" }` and masking failures from `response.ok` checks.
  3. `parseGstRate` used `Number(parsed.gstRate)` directly, so `null`, `""`, or `false` coerced to `0` and matched `allowedGst = [0, 5, 12, 18]`, silently marking missing tax rates as **0% GST tax-exempt**.
  4. `scanPurchaseBill` did not validate `matchedProductId` against `catalogHints` (allowing hallucinated IDs), did not guard null hint objects or negative/`NaN` prices, and unknown `action` values fell through to `ask` (sending `"undefined"` when `prompt` was absent).
  5. Netlify's handler threw HTTP `500` on malformed JSON, did not decode `event.isBase64Encoded`, and non-object JSON bodies (`[]`, `null`, primitives) caused `500` errors on both platforms.
  6. `getTimeoutSignal()` fallback never cleared `setTimeout`, HTTP `400` retry only checked `errText.includes('api key')` instead of `isAuthOrKeyError()`, immediate `hardCapMs` exhaustion returned `500` with `lastError: null`, and unexpected errors leaked raw `err.message`.
  7. `MyDukaan` had zero automated tests and no GitHub Actions CI workflow.
- **Changes Implemented:**
  - Extracted single shared core `api/_gemini-core.js` (`_` prefix keeps it out of Vercel route endpoints while both Vercel and Netlify bundle it cleanly).
  - Reduced `api/gemini.js` to 33 lines (preserving Vercel's `25s`/`21s` timeout budget) and `netlify/functions/gemini.js` to 34 lines (preserving Netlify's `9.2s`/`7.8s` budget and adding `isBase64Encoded` + `requestContext.http.method` support).
  - Fixed all identified upstream HTTP `200` error masking (`502`), GST coercion, unknown-action rejection (`400`), hallucinated `matchedProductId`, invalid/non-object JSON (`400`), negative/`NaN` numeric clamping, fallback timer cleanup, auth-aware HTTP `400` retry guard, pre-loop budget timeout (`504`), and safe generic `500` responses.
  - Added 20 zero-dependency tests in `tests/gemini.test.js` (`node:test` + `node:assert/strict`) covering core helpers, failover/error paths, and both Vercel & Netlify adapters.
  - Added `.github/workflows/ci.yml` running `node --test tests/gemini.test.js` on Node.js 22.
- **Files Modified / Added:**
  - `api/_gemini-core.js` (added)
  - `api/gemini.js` (modified: 741 -> 33 lines)
  - `netlify/functions/gemini.js` (modified: 686 -> 34 lines)
  - `tests/gemini.test.js` (added)
  - `.github/workflows/ci.yml` (added)
- **Tests Performed:**
  - `node --test tests/gemini.test.js` -> **20 passed, 0 failed (7 suites, 219.6 ms)**.
  - `node --check api/_gemini-core.js api/gemini.js netlify/functions/gemini.js tests/gemini.test.js` -> **Syntax OK**.
  - GitHub Actions CI (`test-serverless`) -> **pass (5s)** (`https://github.com/mayursingh24/MyDukaan/actions/runs/53243976478/job/164885519746`).
  - Vercel Preview & Netlify Deploy Preview (`https://deploy-preview-2--mydukaan24.netlify.app`) -> **pass**.
- **Commit Hash:** `ce6576c` (`ce6576c4378f94f52df5b3a898c683afa6c08152`)
- **Pull Request URL:** https://github.com/mayursingh24/MyDukaan/pull/2 (Open)

---

## Upcoming Contribution Queue (From 2027-01-01 Audit)

1. **`mayursingh24/MediLens-AI`:** Add GitHub Actions CI running `pytest`, replace remaining `Model.query.get()` SQLAlchemy 2.0 legacy warnings (`app/__init__.py`, `app/routes/dashboard_routes.py`), audit remaining routes (`medicine_routes.py`, `profile_routes.py`, `prescription_routes.py`) for tenant isolation, and enforce `POST`-only `/logout` with CSRF tokens.
2. **`mayursingh24/jeevanrisk-os`:** Add GitHub Actions CI running the existing 9 pytest workflow tests, bound `_RATE_BUCKETS` memory growth in `util.py`, and expand tests for `services/matching.py`, `services/dispatch.py`, and `services/ai.py` fallbacks.
3. **`mayursingh24/MyDukaan`:** ~~Deduplicate shared Gemini Interactions parsing between `api/gemini.js` and `netlify/functions/gemini.js` and add Node.js unit tests~~ — completed in PR [#2](https://github.com/mayursingh24/MyDukaan/pull/2) (Open, CI + Vercel/Netlify previews passing). Next: add tests for frontend POS/cart math (`js/pos.js`, `js/khata.js`) or review `firestore.rules`.
4. **`mayursingh24/Panchayat`:** Address open issue [#1 — Add Backend Integration for Panchayat App](https://github.com/mayursingh24/Panchayat/issues/1) (design REST API + schema incrementally).
5. **`mayursingh24/c-calculator-with-memory-history`:** Guard `scanf` return values and non-integer/negative exponents in `calculator.c` (and avoid recording menu views/errors into history/memory).
6. **`mdn/content` (OSS fork `mayursingh24/content`):** Verify and prepare PRs for active docs issues such as [#47200](https://github.com/mdn/content/issues/47200) (Temporal `with()` example hour) and [#47192](https://github.com/mdn/content/issues/47192) (missing `xlink` namespace declaration), following MDN contribution guidelines.
7. **`mayursingh24/NOTELENSE-AI`:** Attach repository locally to include in future audit and development rotations.
