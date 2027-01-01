# 100 Days of Code Challenge (2027) — Contribution Tracker

Maintained by Mayur Singh (`mayursingh24`) to track 100 consecutive days of meaningful, verified engineering contributions across personal projects and active open-source repositories.

- **Challenge Start:** 2027-01-01
- **Progress:** 1 / 100 days completed
- **Rules:** Real bug fixes, security hardening, feature work, tests, refactors, performance, and genuine documentation — never empty commits or artificial edits.

---

## Summary Table

| Day | Date | Repository | Category | Summary | Commit | PR |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 2027-01-01 | [mayursingh24/MediLens-AI](https://github.com/mayursingh24/MediLens-AI) | Security Fix / Bug Fix / Testing | Fixed cross-tenant IDOR in medication dose logging, open redirects, rate-limiter memory leak, exception leakage, and path-traversal prefix bypass; added 18 tests (48/48 passing) | `3fbae55` | [#1](https://github.com/mayursingh24/MediLens-AI/pull/1) (Merged) |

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

---

## Upcoming Contribution Queue (From 2027-01-01 Audit)

1. **`mayursingh24/MediLens-AI`:** Add GitHub Actions CI running `pytest`, replace remaining `Model.query.get()` SQLAlchemy 2.0 legacy warnings (`app/__init__.py`, `app/routes/dashboard_routes.py`), audit remaining routes (`medicine_routes.py`, `profile_routes.py`, `prescription_routes.py`) for tenant isolation, and enforce `POST`-only `/logout` with CSRF tokens.
2. **`mayursingh24/jeevanrisk-os`:** Add GitHub Actions CI running the existing 9 pytest workflow tests, bound `_RATE_BUCKETS` memory growth in `util.py`, and expand tests for `services/matching.py`, `services/dispatch.py`, and `services/ai.py` fallbacks.
3. **`mayursingh24/MyDukaan`:** Deduplicate shared Gemini Interactions parsing between `api/gemini.js` (740 lines) and `netlify/functions/gemini.js` (685 lines) into a shared module and add Node.js unit tests.
4. **`mayursingh24/Panchayat`:** Address open issue [#1 — Add Backend Integration for Panchayat App](https://github.com/mayursingh24/Panchayat/issues/1) (design REST API + schema incrementally).
5. **`mayursingh24/c-calculator-with-memory-history`:** Guard `scanf` return values and non-integer/negative exponents in `calculator.c` (and avoid recording menu views/errors into history/memory).
6. **`mdn/content` (OSS fork `mayursingh24/content`):** Verify and prepare PRs for active docs issues such as [#47200](https://github.com/mdn/content/issues/47200) (Temporal `with()` example hour) and [#47192](https://github.com/mdn/content/issues/47192) (missing `xlink` namespace declaration), following MDN contribution guidelines.
7. **`mayursingh24/NOTELENSE-AI`:** Attach repository locally to include in future audit and development rotations.
