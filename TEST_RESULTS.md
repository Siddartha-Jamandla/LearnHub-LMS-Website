# LearnHub Full-Stack Upgrade - Test Results

**Date:** 2026-10-31 (IST)
**Backend:** Python 3.12 stdlib only (`http.server`, `sqlite3`, `json`, `hashlib`, ...)
**Command:** `python3 backend/app.py` → `http://localhost:8000`

## Seed
- `python3 backend/seed.py` → `[seed] done: 10 courses, 54 lessons` ✅
- Re-run is idempotent (skips when courses exist) ✅

## API endpoint tests (curl)

| Test | Expected | Result |
|---|---|---|
| `GET /api/health` | 200, `{"ok":true,"service":"learnhub",...}` | ✅ pass |
| `GET /api/courses` | 200, 10 courses | ✅ pass (first: "Complete Web Development Bootcamp", ₹999) |
| `GET /api/courses/1/lessons` | 200, 6 lessons | ✅ pass (first: "HTML Foundations") |
| `GET /api/courses/999` | 404 | ✅ pass |
| `GET /api/nope` | 404 | ✅ pass |
| `POST /api/register` | 201 + token | ✅ pass |
| `POST /api/register` (same email) | 409 | ✅ pass |
| `POST /api/login` (correct) | 200 + token | ✅ pass |
| `POST /api/login` (wrong password) | 401 | ✅ pass |
| `GET /api/cart` (no token) | 401 | ✅ pass |
| `POST /api/cart` {course_id:1} | 201, cart_item_id | ✅ pass |
| `POST /api/cart` {course_id:2} | 201 | ✅ pass |
| `POST /api/cart` (duplicate) | 409 | ✅ pass |
| `GET /api/cart` (auth) | 2 items with course details | ✅ pass |
| `POST /api/checkout` | 200, order_id=1, total ₹1798 (999+799), enrolled [1,2] | ✅ pass |
| `GET /api/cart` after checkout | 0 items (cart cleared) | ✅ pass |
| `GET /api/enrollments` | 2 enrolments, progress 0.0 | ✅ pass |
| `PUT /api/enrollments/1/progress` {45} | 200, progress_percent 45.0 | ✅ pass |
| `GET /api/my-courses` | 2 courses, progress 45.0, lesson_count 6 | ✅ pass |
| `DELETE /api/cart/:id` | 200 "Removed from cart" | ✅ pass |
| `POST /api/logout` then `GET /api/cart` | 200 then 401 (token invalidated) | ✅ pass |

## Static serving

| Test | Result |
|---|---|
| `GET /` → index.html (`<title>LearnHub - Learn. Grow. Succeed.</title>`) | ✅ pass |
| `GET /courses.html` | ✅ 200 |
| `GET /js/api.js` → integration script, `text/javascript` | ✅ pass |
| `OPTIONS /api/courses` (CORS preflight) | ✅ 204 + `Access-Control-Allow-Origin: *` |

## Frontend JS

- `node --check js/api.js` ✅
- `node --check js/auth.js` ✅

## Notes
- Test user `test@example.com` was used for the auth/cart/checkout flow and
  removed afterwards; the database was re-seeded fresh so it ships with only
  the 10 courses and 54 lessons.
- Password hashing verified indirectly: correct password logs in, wrong
  password gets 401; stored value is `salt$sha256(salt+password)`.
- The full user journey tested end-to-end: **register → login → browse
  courses → view lessons → add to cart → checkout (enrolled + order created)
  → track progress → my-courses → logout**.

## Re-test — 2026-11-09 (IST)

Live `backend/app.py` on a scratch SQLite DB (seeded: 16 courses, 6 lessons
each where seeded), port 8143. **30 checks, all passing.** Covers the
endpoints added since the 31 Oct run — admin stats, public certificate
verification, course progress summary, unenroll, course sort,
my-certificates — plus the full register → enrol → complete → certificate
→ unenroll journey and the frontend wiring behind it (`my-courses.html`
Unenroll button + certificate link, `courses.html` Newest sort).

| Test | Expected | Result |
|---|---|---|
| `GET /api/health` | 200 | ✅ pass |
| `GET /api/courses?per_page=50` | 200, 16 courses, every row has `created_at` | ✅ pass |
| `GET /api/courses?sort=bad` | 400 | ✅ pass |
| `GET /api/courses?sort=newest` | 200, newest `created_at` first | ✅ pass |
| `GET /api/search?q=python` | 200, Python course found | ✅ pass |
| `POST /api/register` + `POST /api/login` | 201 / 200 + token | ✅ pass |
| `POST /api/cart` + `POST /api/checkout` | enrolled | ✅ pass |
| `GET /api/my-courses` | 1 enrolment | ✅ pass |
| `GET /api/courses/:id/lessons` | lessons listed | ✅ pass |
| `POST /api/lessons/:id/complete` (all lessons) | 200 each | ✅ pass |
| `GET /api/courses/:id/progress` | 100%, `certificate_code` present | ✅ pass |
| `GET /api/certificates` | 1 certificate | ✅ pass |
| `GET /api/certificates/verify/:code` | 200, `valid: true` | ✅ pass |
| `GET /api/certificates/verify/LH-DOESNOTEXIST` | 404, `valid: false` | ✅ pass |
| `POST /api/reviews` + `GET /api/courses/:id/reviews` | 201, listed | ✅ pass |
| `POST /api/wishlist` + `GET /api/wishlist` | 201, 1 item | ✅ pass |
| `GET /api/admin/stats` (admin key) | 200 | ✅ pass |
| `GET /api/admin/stats` (no key) | 403 | ✅ pass |
| `POST /api/contact` | 201 | ✅ pass |
| `DELETE /api/enrollments/:course_id` | 200 | ✅ pass |
| `GET /api/my-courses` after unenroll | 0 enrolments | ✅ pass |
| `GET /api/certificates` after unenroll | certificate kept (1) | ✅ pass |
| `GET /api/courses/:id/progress` after unenroll | 403 (must be enrolled) | ✅ pass |
| `DELETE /api/enrollments/:course_id` again | 404 | ✅ pass |

## Notes

- Test user `test09lh@example.com` was used for the auth/cart/checkout flow
  and lived only in the scratch DB, which was deleted after the run.
- Seeded courses all share one `created_at` second (same seed run), so the
  `sort=newest` check verifies non-increasing `created_at` order, not a
  strict date spread.

---

## Learn Hub build — backend tests (9 Nov 2026, ~19:00 IST)

Tested locally only, against a throwaway DB (`DB_PATH=/tmp/lh-test/test.db`,
`PORT=8123`, seeded fresh with `backend/seed.py`). The committed
`backend/learnhub.db` was NOT touched (mtime still 8 Nov 18:02) and the live
site was not touched. `python3 -m py_compile backend/app.py` ✅.
Full curl log: `/tmp/lh-test/run_tests.sh` + `/tmp/lh-test/results.txt`
(temp files, not in the repo).

| Test | Result |
|---|---|
| `GET /api/health` | ✅ 200, `error_bot` healthy |
| `GET /api/courses?per_page=50` | ✅ 17 courses; C++ id 17, ₹999; flagships 1, 3, 14, 15, 17 present |
| `GET /api/courses/17/lessons` | ✅ 6 lessons (Setup, Variables, Control Flow, Functions, OOP, STL) |
| `POST /api/register` | ✅ 201, `otp_required: true`, NO token issued |
| `POST /api/login` (password correct, no OTP yet) | ✅ 200, `otp_required: true`, NO token |
| `POST /api/auth/request-otp` | ✅ 200, 6-digit `demo_otp` + demo-mode note; plain OTP never logged/stored (SHA256 hash only) |
| `POST /api/auth/verify-otp` wrong code | ✅ 401 "Incorrect OTP" |
| `POST /api/auth/verify-otp` correct code | ✅ 200, 64-char token, `email_verified` set, `lh_token` cookie set |
| OTP rate limit (6 requests/hour/email) | ✅ 6th request 429 |
| Notes CRUD (`POST/GET?q=/PUT/DELETE /api/me/notes`) | ✅ pass; 2nd user sees empty list (per-user isolation) |
| `GET /api/courses/17/assignments` | ✅ 1 assignment "Two Sum in C++"; 5 seeded total (C++ 17, DSA 14, Python 3, Java 15, Web Dev 1) |
| Assignment `start` without enrolment | ✅ 403 "Enrol in this course…" |
| `POST /api/checkout` | ✅ 200, `gateway: razorpay-test-mock`, `test_mode: true`, payment id 1, `order_id LH-3E74D515CB`, `gateway_order_id LH-TEST-…`, total ₹999; NO enrolment yet |
| `POST /api/payments/1/verify` wrong signature | ✅ 401 "Invalid payment signature" |
| `POST /api/payments/1/verify` correct demo signature | ✅ 200, enrolled in course 17, order row created, cart cleared |
| `GET /api/payments/me` | ✅ 1 payment, status `paid`, ₹999 |
| `GET /api/me/dashboard` | ✅ `purchase_history` (1 paid payment) + `resources` (C++, 6 lessons) |
| Assignment `start` after enrolment | ✅ 200, `attempt_id` 1, 30 min |
| Assignment `event` tab_switch x4 | ✅ counters 1→4, `flagged: true` after the 4th (>3); paste + rightclick counted |
| Assignment `submit` (keyword-matching code) | ✅ 200, score 100/100, `flagged: true` |
| Shield: SQLi `UNION SELECT` in query | ✅ 403 (after fix: first run scanned the encoded URL and missed it — fixed to scan the percent-decoded target; retested 403) |
| Shield: XSS `<script>` in query | ✅ 403 |
| Shield: encoded path traversal `%2e%2e%2f`, `DROP TABLE` | ✅ 403 each; events persisted in `security_events` |
| Shield: normal search / course fetch | ✅ 200 (no false positives) |
| Brute force: 5 bad logins then 6th | ✅ 401 x5, then 429 block; `brute_force` high-severity event logged |
| `GET /api/admin/security` as non-admin | ✅ 403 |
| Admin register (`siddarthajamandla@gmail.com`) + OTP | ✅ `is_admin: true` (Gmail-admin grant intact) |
| `GET /api/admin/security` as admin | ✅ counts `{total: 6, blocked: 1, brute_force: 1, failed_login: 5}` |
| `GET /api/admin/security/stats`, `/api/admin/audit-logs` | ✅ stats + real audit rows (register, otp_verified, payment_verified, assignment_*) |
| `GET /api/admin/payments` | ✅ `total_revenue: 999`, 1 payment |
| `GET /api/admin/assignments/attempts` | ✅ 1 attempt, flagged 1, score 100 |
| `GET /api/admin/stats` | ✅ `revenue_from_payments: 999` |
| `GET /api/errors` as admin | ✅ 200, `errors: []` (no runtime errors during tests) |
| `GET /super-admin.html` anonymous / non-admin / admin | ✅ 404 / 404 / 200 |
| Admin course CRUD (create → price update → delete) | ✅ instant reflection; `GET /api/courses/:id` sends `Cache-Control: no-store`; delete → 404 |
| `GET /api/me/notes` unauthenticated | ✅ 401 |

## Notes / known issues (backend)
- One pre-existing bug found, NOT introduced here: `GET /api/enrollments`
  returns the course object without its `id` (the `SELECT e.id, …, c.*`
  has two `id` columns and `dict(row)` keeps only one). Enrolment itself
  works — verified via dashboard `resources` + assignment start. Left
  unfixed as out of scope; worth a one-line fix in a follow-up.
- Checkout is now two-step (checkout → verify) by design: the old
  "checkout enrols immediately" behaviour is replaced by the mock-gateway
  flow. Old `TEST_RESULTS.md` checkout rows describe the previous behaviour.
- Unverified users cannot obtain a token at all (tokens are issued only by
  `verify-otp`), so the checkout `email_verified` guard is defence-in-depth
  and is not reachable via the public API.
- Assignment scoring is a documented heuristic (share of expected keywords
  present in the submitted code), not code execution — the backend runs no
  untrusted code.
- Test users (`test@example.com`, `second@example.com`,
  `siddarthajamandla@gmail.com` as admin) exist only in the throwaway
  `/tmp/lh-test/test.db`, not in the repo DB.

---

## Learn Hub merge — re-test (9 Nov 2026, ~19:30 IST)

Merged branch `learn-hub` (69b0525, Learn Hub work built on dae737d) onto
origin/main c759063 (professional LMS live). Tested locally only: whole repo
copied to /tmp/lh-merge-test, fresh DB via `backend/seed.py`
(`DB_PATH=/tmp/lh-merge-test/test.db`, `PORT=8123`). The committed
`backend/learnhub.db` was NOT touched (mtime still 8 Nov 18:02) and the live
site was not touched. `python3 -m py_compile backend/app.py` ✅, no duplicate
handler definitions, all Learn Hub + professional routes present (93 routes).

First run: **42/45 checks passing.** The 3 "failures" were test-script
artefacts, all re-verified in a second run:

| Test | Result |
|---|---|
| `GET /api/health` | ✅ 200, error_bot healthy |
| `GET /api/courses?per_page=50` | ✅ 17 courses; C++ id 17, ₹999 |
| `POST /api/register` / `POST /api/login` | ✅ 201/200, `otp_required: true`, NO token issued |
| `POST /api/auth/request-otp` + `verify-otp` (wrong, then right) | ✅ 200, 6-digit demo OTP; wrong code 401; correct code → 64-char token, `email_verified` set |
| Notes CRUD `POST/GET/PUT/DELETE /api/me/notes` | ✅ pass; deleted note no longer listed |
| `GET /api/courses/17/assignments` | ✅ 1 assignment "Two Sum in C++" |
| Assignment `start` without enrolment | ✅ 403 "Enrol in this course…" |
| `POST /api/cart` + `POST /api/checkout` | ✅ 200, `gateway: razorpay-test-mock`, `test_mode: true`, pending payment, NO enrolment yet |
| `POST /api/payments/:id/verify` wrong / correct signature | ✅ 401 / 200, enrolled in course 17, cart cleared |
| `GET /api/payments/me`, `GET /api/me/dashboard` | ✅ 1 paid payment; `purchase_history` + `resources` present |
| Assignment `start` after enrolment | ✅ 200, `attempt_id` returned |
| Assignment `event` tab_switch x4 (with `attempt_id`) | ✅ counters 1→4, `flagged: true` after 4th (>3); paste counted too |
| Assignment `submit` (with `attempt_id`) | ✅ 200, score 50/100 — correct: submitted code matched 2 of 4 expected keywords (`unordered_map`, `return`; missing `target`, `nums`) |
| Shield: `UNION SELECT`, `<script>` in query | ✅ 403 each; normal search still 200 |
| Admin (`siddarthajamandla@gmail.com` + OTP) `is_admin: true` | ✅ Gmail-admin grant intact |
| `GET /api/admin/security`, `/api/admin/audit-logs`, `/api/admin/payments` as admin | ✅ 200; non-admin 403 |
| `GET /super-admin.html` anon / non-admin / admin | ✅ 404 / 404 / 200 |
| `GET /api/learning-paths` | ✅ 4 paths |
| `GET /api/search?q=python`, `GET /api/leaderboard` | ✅ 200 |
| `GET /api/courses?sort=newest` | ✅ 200 (Newest First restored in merge — Learn Hub had dropped it) |
| `GET /api/courses/3/final-exam` (enrolled) | ✅ 200, questions returned |
| `GET /api/me/notifications` | ✅ 200 |
| `dashboard.html`, `notes.html`, `exam.html` | ✅ 200 each |

## Merge notes / known gaps (carried over, not introduced by the merge)

- C++ flagship course (id 17) has lessons but **no quiz bank yet**, so
  `GET /api/courses/17/final-exam` returns "This course has no quiz
  questions yet" (correct behaviour; the endpoint works — verified on
  course 3). Follow-up: seed C++ quizzes.
- Threat shield scans the URL path + query for all methods (shared `_route`
  handler) but does NOT scan JSON request bodies (`_shield_scan_body` is
  mentioned in a comment only). Parameterised queries still protect the DB;
  body scanning is a follow-up hardening item.
  **Done 2026-11-10 for auth/checkout writes** (`/api/register`,
  `/api/login`, `/api/auth/*`, `/api/checkout`, `/api/payments/*` — see
  the 2026-11-10 shield section below). Bodies on other endpoints stay
  unscanned by design.
- Pre-existing bug (found by the Learn Hub build, not the merge):
  `GET /api/enrollments` returns the course object without its `id`
  (two `id` columns in the SELECT, `dict(row)` keeps one). Enrolment itself
  works. Worth a one-line fix in a follow-up.
  **Fixed 2026-11-10** (`e.id AS enrollment_id`; see the 2026-11-10
  enrolments section below).
- Checkout is two-step by design (checkout → payment verify → enrolment):
  the old "checkout enrols immediately" behaviour is replaced by the
  mock-gateway flow. Old TEST_RESULTS rows describing the previous
  behaviour are historical.

---

## Daily upgrade — 2026-11-10 (IST): enrolments id fix

`GET /api/enrollments` returned the wrong `id`: the query
`SELECT e.id, ..., c.*` has two `id` columns and `dict(row)` kept the
course id, so the enrolment id was the course id and the nested course
had no `id` at all (the frontend `updateProgress(enrollmentId)` was
therefore calling the wrong id). Fixed by aliasing
`e.id AS enrollment_id`, mirroring `GET /api/my-courses`.

Tested on a scratch DB from this commit's `backend/app.py` (port 8141,
seeded fresh, OTP + test-mode checkout flow): **19 checks, all passing**.
Enrolled in course 2 first (enrolment row id 1, course id 2): the API
returned `id: 1` with `course.id: 2`, matching the `enrollments` table
row, and `PUT /api/enrollments/1/progress` worked with the returned id.

---

## Daily upgrade — 2026-11-10 (IST): shield scans auth/checkout JSON bodies

The code comment claimed JSON bodies were scanned via `_shield_scan_body`,
but no such scan existed — only the URL path/query was scanned. Now
`_route` reads the raw body once for POST/PUT to `/api/register`,
`/api/login`, `/api/auth/*`, `/api/checkout` and `/api/payments/*`, scans
it with the same patterns, blocks with 403 + a `security_events` row, and
caches it for `_read_json`. Bodies on other endpoints are deliberately
NOT scanned: notes, assignments and reviews legitimately contain code and
study text (a SQL student's note can say `DROP TABLE`), and all queries
are parameterised.

Tested on a scratch DB from this commit's `backend/app.py` (port 8143):
**35 checks, all passing** (same run also covers the item-1 enrolments
fix and the item-3 quiz bank). SQLi in a register body, XSS in a login
body, SQLi in a request-OTP body and SQLi in a checkout body all return
403 and appear in `GET /api/admin/security` as `(JSON body)` blocks; a
normal checkout still returns 200 afterwards; a study note containing
`DROP TABLE` is saved and searchable (not blocked).

---

## Daily upgrade — 2026-11-10 (IST): Web Development Bootcamp quiz bank

`backend/content/webdev.json` adds the missing quiz bank for Complete Web
Development Bootcamp (course 1): 6 lessons x 5 MCQs (30 questions), 1
practice task per lesson and short lesson bodies, loaded by the existing
`seed_content` loader (seed totals now 6 courses, 52 lessons, 276 MCQs,
179 tasks). The final exam previously 404'd for this course ("This course
has no quiz questions yet").

Tested on a scratch DB (port 8143, same 35-check run as items 1-2):
`GET /api/courses/1/final-exam` returns 10 questions with 4 options each
and no answers; submitting the correct answers scores 10/10; lesson 1's
quiz returns 5 questions. 11 courses still have no quiz bank (their final
exams still 404 with the same message) — follow-up content work.

---

## Daily upgrade — 2026-11-13 (IST): JavaScript quiz bank

`backend/content/javascript.json` adds the missing quiz bank for
JavaScript: From Beginner to Advanced (course 2): 6 lessons x 5 MCQs
(30 questions), 1 practice task per lesson and short lesson bodies,
loaded by the existing `seed_content` loader (seed totals now
7 courses, 58 lessons, 306 MCQs, 185 tasks). The final exam previously
404'd for this course ("This course has no quiz questions yet").

Tested on a scratch DB (port 8151, live `backend/app.py`, OTP +
enrolment flow): `GET /api/courses/2/final-exam` returns 10 questions
with 4 options each and no answers; submitting the correct answers
scores 10/10; lesson 1's quiz returns 5 questions (free preview) and
lesson 2's quiz returns 5 questions (enrolled). Same 45-check run also
verified the Machine Learning and Deep Learning banks (separate
commits) and the pre-existing Python bank (50 MCQs, still 10/10).

---

## Daily upgrade — 2026-11-13 (IST): Deep Learning quiz bank

`backend/content/deep-learning.json` adds the missing quiz bank for
Deep Learning & Neural Networks (course 5): 6 lessons x 5 MCQs
(30 questions), 1 practice task per lesson and short lesson bodies,
loaded by the existing `seed_content` loader (seed totals now
8 courses, 64 lessons, 336 MCQs, 191 tasks). The final exam previously
404'd for this course ("This course has no quiz questions yet").
Course 3 (Python) already had a full bank live (10 lessons, 50 MCQs),
so this run built the next uncovered course instead of overwriting it.

Tested on a scratch DB (port 8151, live `backend/app.py`, OTP +
enrolment flow): `GET /api/courses/5/final-exam` returns 10 questions
with 4 options each and no answers; submitting the correct answers
scores 10/10; lesson 1's quiz returns 5 questions (free preview) and
lesson 2's quiz returns 5 questions (enrolled). Same 45-check run also
verified the JavaScript and Machine Learning banks (separate commits)
and the pre-existing Python bank (50 MCQs, still 10/10).

---

## Daily upgrade — 2026-11-13 (IST): Machine Learning quiz bank

`backend/content/machine-learning.json` adds the missing quiz bank for
Machine Learning with Python (course 4): 6 lessons x 5 MCQs
(30 questions), 1 practice task per lesson and short lesson bodies,
loaded by the existing `seed_content` loader (seed totals now
9 courses, 70 lessons, 366 MCQs, 197 tasks). The final exam previously
404'd for this course ("This course has no quiz questions yet").
7 of the 12 base courses still have no quiz bank (Data Science with
SQL & Python, UI/UX Design, React, Digital Marketing, Django,
TypeScript, Git & GitHub) — follow-up content work.

Tested on a scratch DB (port 8151, live `backend/app.py`, OTP +
enrolment flow): `GET /api/courses/4/final-exam` returns 10 questions
with 4 options each and no answers; submitting the correct answers
scores 10/10; lesson 1's quiz returns 5 questions (free preview) and
lesson 2's quiz returns 5 questions (enrolled). Same 45-check run also
verified the JavaScript and Deep Learning banks (separate commits)
and the pre-existing Python bank (50 MCQs, still 10/10).

---

## Daily upgrade — 2026-11-14 (IST): Data Science with SQL & Python quiz bank

`backend/content/data-science.json` adds the missing quiz bank for
Data Science with SQL & Python (course 6): 6 lessons x 5 MCQs
(30 questions), 1 practice task per lesson and short lesson bodies,
loaded by the existing `seed_content` loader (seed totals now
10 courses, 76 lessons, 396 MCQs, 203 tasks). The final exam previously
404'd for this course ("This course has no quiz questions yet").
6 of the 12 base courses still have no quiz bank (UI/UX Design, React, Digital Marketing, Django, TypeScript, Git & GitHub) — follow-up content work.

Tested on a scratch DB (port 8152, live `backend/app.py`, OTP +
enrolment flow): `GET /api/courses/6/final-exam` returns 10 questions
with 4 options each and no answers; submitting the correct answers
scores 10/10; lesson 1's quiz returns 5 questions (free preview) and
lesson 2's quiz returns 5 questions (enrolled). Same 45-check run also
verified the other two banks built today (separate commits)
and the pre-existing Python bank (50 MCQs, still 10/10).

---

## Daily upgrade — 2026-11-14 (IST): UI/UX Design Fundamentals quiz bank

`backend/content/ui-ux.json` adds the missing quiz bank for
UI/UX Design Fundamentals (course 7): 6 lessons x 5 MCQs
(30 questions), 1 practice task per lesson and short lesson bodies,
loaded by the existing `seed_content` loader (seed totals now
11 courses, 82 lessons, 426 MCQs, 209 tasks). The final exam previously
404'd for this course ("This course has no quiz questions yet").
5 of the 12 base courses still have no quiz bank (React, Digital Marketing, Django, TypeScript, Git & GitHub) — follow-up content work.

Tested on a scratch DB (port 8152, live `backend/app.py`, OTP +
enrolment flow): `GET /api/courses/7/final-exam` returns 10 questions
with 4 options each and no answers; submitting the correct answers
scores 10/10; lesson 1's quiz returns 5 questions (free preview) and
lesson 2's quiz returns 5 questions (enrolled). Same 45-check run also
verified the other two banks built today (separate commits)
and the pre-existing Python bank (50 MCQs, still 10/10).

---

## Daily upgrade — 2026-11-14 (IST): React - Build Modern Web Apps quiz bank

`backend/content/react.json` adds the missing quiz bank for
React - Build Modern Web Apps (course 8): 6 lessons x 5 MCQs
(30 questions), 1 practice task per lesson and short lesson bodies,
loaded by the existing `seed_content` loader (seed totals now
12 courses, 88 lessons, 456 MCQs, 215 tasks). The final exam previously
404'd for this course ("This course has no quiz questions yet").
4 of the 12 base courses still have no quiz bank (Digital Marketing, Django, TypeScript, Git & GitHub) — follow-up content work.

Tested on a scratch DB (port 8152, live `backend/app.py`, OTP +
enrolment flow): `GET /api/courses/8/final-exam` returns 10 questions
with 4 options each and no answers; submitting the correct answers
scores 10/10; lesson 1's quiz returns 5 questions (free preview) and
lesson 2's quiz returns 5 questions (enrolled). Same 45-check run also
verified the other two banks built today (separate commits)
and the pre-existing Python bank (50 MCQs, still 10/10).

---

## Daily upgrade — 2026-11-16 (IST): TypeScript: Static Typing for JavaScript quiz bank

`backend/content/typescript.json` adds the missing quiz bank for
TypeScript: Static Typing for JavaScript (course 11): 6 lessons x 5 MCQs
(30 questions), 1 practice task per lesson and short lesson bodies,
loaded by the existing `seed_content` loader (seed totals after this
bank: 13 courses, 94 lessons, 486 MCQs, 221 tasks — LH1/LH2 staged
and land separately). The final exam previously
404'd for this course ("This course has no quiz questions yet").
3 of the 12 base courses still have no quiz bank (Digital Marketing, Django, Git & GitHub) — follow-up content work.

Tested on a scratch DB (port 8155, live `backend/app.py`, OTP +
enrolment flow): `GET /api/courses/11/final-exam` returns 10 questions
with 4 options each and no answers; submitting the correct answers
scores 10/10; lesson 1's quiz returns 5 questions (free preview) and
lesson 2's quiz returns 5 questions (enrolled). Same 15-check run also
verified the pre-existing Python bank still holds 50 MCQs.

---

## Daily upgrade — 2026-11-17 (IST): Digital Marketing Masterclass quiz bank

`backend/content/digital-marketing.json` adds the missing quiz bank for
Digital Marketing Masterclass (course 9): 6 lessons x 5 MCQs
(30 questions), 1 practice task per lesson and short lesson bodies,
loaded by the existing `seed_content` loader (seed totals now
14 courses, 100 lessons, 516 MCQs, 227 tasks). The final exam previously
404'd for this course ("This course has no quiz questions yet").
2 of the 12 base courses still have no quiz bank (Django, Git & GitHub) — follow-up content work.

Tested on a scratch DB (port 8156, live `backend/app.py`, OTP +
enrolment flow): `GET /api/courses/9/final-exam` returns 10 questions
with 4 options each and no answers; submitting the correct answers
scores 10/10; lesson 1's quiz returns 5 questions (free preview) and
lesson 2's quiz returns 5 questions (enrolled). Same 15-check run also
verified the pre-existing Python bank (50 MCQs, still 10/10).

---

## Daily upgrade — 2026-11-17 (IST): Django Full-Stack Web Development quiz bank

`backend/content/django.json` adds the missing quiz bank for
Django Full-Stack Web Development (course 10): 6 lessons x 5 MCQs
(30 questions), 1 practice task per lesson and short lesson bodies,
loaded by the existing `seed_content` loader (seed totals after this
bank: 15 courses, 106 lessons, 546 MCQs, 233 tasks — LH1 Digital
Marketing lands in the same run, immediately before this commit). The final exam previously
404'd for this course ("This course has no quiz questions yet").
1 of the 12 base courses still has no quiz bank (Git & GitHub) — follow-up content work.

Tested on a scratch DB (port 8157, live `backend/app.py`, OTP +
test-mode checkout enrolment flow): `GET /api/courses/10/final-exam`
returns 10 questions with 4 options each and no answers; submitting
the correct answers scores 10/10 (+50 XP); every lesson's quiz
returns 5 questions (free preview for lesson 1, enrolled for the
rest) and every lesson's tasks endpoint returns 1 task. Same
17-check run also verified the pre-existing banks are unchanged
(Python 50 MCQs, Digital Marketing 30) and the
Digital Marketing preview lesson still returns 5 questions.

---

## Daily upgrade — 2026-11-17 (IST): Git & GitHub: Version Control Mastery quiz bank

`backend/content/git-github.json` adds the missing quiz bank for
Git & GitHub: Version Control Mastery (course 12): 6 lessons x 5 MCQs
(30 questions), 1 practice task per lesson and short lesson bodies,
loaded by the existing `seed_content` loader (seed totals after this
bank: 16 courses, 112 lessons, 576 MCQs, 239 tasks — LH1 Digital
Marketing and LH2 Django land in the same run, immediately before
this commit). The final exam previously
404'd for this course ("This course has no quiz questions yet").
All 12 base courses now have a quiz bank — every base course's final exam works.

Tested on a scratch DB (port 8158, live `backend/app.py`, OTP +
enrolment flow): `GET /api/courses/12/final-exam` returns 10 questions
with 4 options each and no answers; submitting the correct answers
scores 10/10; lesson 1's quiz returns 5 questions (free preview) and
lesson 2's quiz returns 5 questions (enrolled). Same 16-check run also
verified the pre-existing Python bank (50 MCQs, still 10/10) and the
Digital Marketing and Django banks (30 MCQs each).

---

## Daily upgrade — 2026-11-23 (IST): quiz best score on the lesson page

`GET /api/lessons/:id/quiz/best` returns the signed-in learner's best quiz
score for a lesson (highest percent, then most recent), the attempt count
and the 5 most recent attempts (score/total/percent/when). Same access rule
as the lesson quiz (preview = public, otherwise enrolled; 401 when signed
out, 403 when not enrolled, 404 for an unknown lesson). The lesson page
shows "Your best: X / Y (Z%) · N attempts" above the quiz plus the recent
attempts, and refreshes it after each submit — retakes now visibly improve.

Tested on a scratch DB (port 8161, live `backend/app.py`, OTP + test-mode
checkout enrolment flow): 21 checks, all passing — health, register/OTP/
verify for two users, courses/lessons, 401/403/404 guards, 0-attempt best
(null), three submits (all-0, all-correct, 1-wrong) then best = full score
100% with 3 attempts and newest-first recent list, cross-user isolation
(second user sees 0 attempts), cart + test-mode checkout + payment verify
enrolment, best on an enrolled non-preview lesson, and the
learn-progress regression. JS: `node --check` clean on `js/api.js` and on
the lesson page's inline script; `getQuizBest` helper + `quizBest` display
wired in `lesson.html`.

---

## Daily upgrade — 2026-11-23 (IST): change password

`POST /api/me/change-password` lets the signed-in learner change their own
password: `{current_password, new_password}` (new 6–128 chars, different
from current). Wrong current password → 401; missing/short/unchanged new
password → 400. On success every OTHER session token is revoked, so a
stolen session cannot survive a password change — the token used for the
request stays valid so the user is not signed out mid-change. The profile
page Settings card has a change-password form (current / new / confirm,
mismatch caught in the browser) wired to a new `LearnHubAPI.changePassword`
helper.

Tested on a scratch DB (port 8162, live `backend/app.py`, OTP flow):
17 checks, all passing — health, register/OTP/verify, two concurrent
sessions, 401 unauthenticated, 400 missing/short/same-as-current, 401 wrong
current password, successful change, old password no longer logs in, new
password logs in, the other session is revoked (401) while the current
session still works, and a chained change with the new password. JS:
`node --check` clean on `js/api.js` and on the profile page's inline script.

---

## Daily upgrade — 2026-11-23 (IST): export my notes as Markdown

`notes.html` gains an "Export notes (.md)" button next to "+ New note". It
downloads the notes currently listed (all notes when no search is active)
as one Markdown file (`learnhub-notes-YYYY-MM-DD.md`), grouped by course
with each note's title, date and full body — built entirely in the browser
from the notes already loaded, no new endpoint. The builder is a pure
`buildNotesMarkdown(notes, courseTitles)` function: empty list → header
only; unknown course id → "Course <id>"; untitled notes → "Untitled".

Tested: 10 Node unit checks on the builder extracted from the page (empty
list, grouping, ordering, untitled, verbatim bodies, singular/plural) —
all passing; `node --check` clean on the page's inline script; and an
11-check scratch-DB smoke test (port 8163, OTP flow) of the notes API the
page reads — create with/without course, list, search, update, delete.

---

## Daily upgrade — 2026-11-25 (IST): enrolment + lesson-progress lookup indexes

Two hot queries had no usable index: enrolment counts per course
(`SELECT COUNT(*) FROM enrollments WHERE course_id = ?`, hit by the course
page and admin stats) could not use the `UNIQUE (user_id, course_id)`
auto-index, which is ordered by user first; and the progress counts join
`lesson_progress` to `lessons` on `lesson_id`, which only had a `user_id`
index. `backend/schema.sql` now adds `idx_enroll_course ON
enrollments(course_id)` and `idx_lesson_progress_lesson ON
lesson_progress(lesson_id)` (`CREATE INDEX IF NOT EXISTS`, so existing
databases pick them up on the next startup when `init_db()` runs the
schema). The README's index paragraph now names them and says why the
unique index alone is not enough.

Tested: scratch-DB smoke test (port 8171, OTP flow) — see
`hidden_files/test_learnhub_2026-11-25_item1.py` — **14/14 checks passed**.
Both indexes exist in
`sqlite_master` after boot; `/api/health` ok; register → enrol → complete
a lesson → course progress and admin stats still return the right counts.

---

## Daily upgrade — 2026-11-25 (IST): My Courses trusts the API empty state

`my-courses.html` tried the backend first, but when `GET /api/my-courses`
returned an empty list it fell through to the legacy localStorage
rendering: a signed-in user with no enrolments (and any stale `myCourses`
entry) saw phantom courses with a fake 25% progress bar and a
"Continue learning" button that only showed an alert. Now, when the API
answers with an empty array, the page renders the shared "No courses yet"
empty state (`renderMyCoursesEmpty`, also used by the legacy path); the
legacy fallback only runs when the backend is unreachable or the user is
signed out.

Tested: `node --check` clean on the page's inline script, plus a Node
harness (`hidden_files/test_learnhub_2026-11-25_item2.js`, 10 checks) driving
the extracted decision logic with a stubbed API — empty array → empty
state, one course → cards, API down → legacy list, checkApi error →
legacy empty state; and a 6-check scratch-DB smoke test (port 8172,
`hidden_files/test_learnhub_2026-11-25_item2.py`) confirming
`GET /api/my-courses` returns an empty list for a fresh user.

---

## Daily upgrade — 2026-11-25 (IST): timing-safe admin-key comparison

`_require_admin` in `backend/app.py` compared the supplied admin key with
a plain `==` against `API_SECRET` — a string comparison that returns
earlier the sooner two strings differ, leaking how much of a guessed key
matches through response timing. The key gates every admin route, so the
comparison is now `hmac.compare_digest(key, API_SECRET)` (`hmac` was
already imported). Behaviour is unchanged otherwise: a correct key (via
`?key=` or the `X-Admin-Key` header) still passes, a wrong or missing key
still gets 403, and a signed-in admin user still passes without a key.
The README's Admin API section now says the comparison is constant-time.

Tested: scratch-DB smoke test (port 8173, `API_SECRET` set to a known
test value; `hidden_files/test_learnhub_2026-11-25_item3.py`) — 10 checks:
health ok, correct key via `?key=` → 200, correct key via `X-Admin-Key`
→ 200, wrong key → 403, missing key → 403, empty key → 403, near-miss key
(same length, one char off) → 403, and the source uses `compare_digest`
with no remaining `== API_SECRET`.

---

## Daily upgrade — 2026-11-28 (IST): timing-safe password comparison

`verify_password` compared SHA-256 hex digests with plain `==`. It now
uses `hmac.compare_digest`, so the comparison runs in constant time
regardless of how many characters match.

Test: scratch-DB smoke test (port 8174,
`hidden_files/test_learnhub_2026-11-28_item1.py`) — 12 checks: health
ok, register + OTP verify signs a user in (correct password verifies),
login with the wrong password → 401, login with a near-miss password →
401, change-password with the correct current password works, with a
wrong current password → 401, and the source uses `compare_digest` in
`verify_password` with no remaining `== digest`.

---

## Daily upgrade — 2026-11-28 (IST): timing-safe OTP comparison

The OTP check in `api_auth_verify_otp` compared hex digests with plain
`!=`. It now uses `hmac.compare_digest`, so a wrong OTP reveals nothing
about how many characters matched.

Test: scratch-DB smoke test (port 8175,
`hidden_files/test_learnhub_2026-11-28_item2.py`) — 14 checks: health
ok, register + request-otp, the correct OTP verifies and issues a token,
a wrong OTP → 401 and increments attempts, a near-miss OTP → 401, five
wrong OTPs in a row → 401 each and the 6th attempt → 429 (code locked),
and the source uses `compare_digest` for the OTP with no remaining
`!= row["code_hash"]`.

---

## Daily upgrade — 2026-11-28 (IST): course search treats wildcards literally

Both public search paths interpolated the raw query into `LIKE`
patterns, so `%`/`_` acted as wildcards — and the personal-notes search
(`GET /api/me/notes?q=`) did the same. A `_like_escape` helper now
escapes `\`, `%`, `_` and all three endpoints use `ESCAPE '\'`, making
searches literal.

Test: scratch-DB smoke test (port 8176,
`hidden_files/test_learnhub_2026-11-28_item3.py`) — 22 checks: health
ok, 5 probe courses created via the admin API, search `100%` returns
only the `100%` course (not the `1000` one) in both `/api/courses` and
`/api/search`, search with `_` matches literally in both, `C++` still
finds its course, plain search and category/level filters still work,
two personal notes created and `GET /api/me/notes?q=100%` returns only
the literal match, and the source uses `_like_escape` with `ESCAPE` in
all three search endpoints and no raw `%{search}` / `%{q}%` pattern
remains.
---

## Daily upgrade — 2026-11-30 (IST): admin user search treats wildcards literally

The admin user search (`GET /api/admin/users?q=`) interpolated the raw
query into `LIKE` patterns, so `%`/`_` acted as wildcards. It now
escapes them with the shared `_like_escape` helper and `ESCAPE '\'`,
making admin searches literal.

Test: scratch-DB smoke test (port 8177,
`hidden_files/test_learnhub_2026-11-30_item1.py`) — 16 checks: health
ok, 4 probe users registered via the API, search `100%` returns only
the `100%` user, a bare `%` returns only that user (not the whole
table), search `a_b` matches literally (not `axb`), search `_` returns
only the `a_b` user, plain search `1000` still works, the unfiltered
list still returns everyone, and the source uses `_like_escape` with
`ESCAPE` in `api_admin_users` with no raw `%{q.lower()}%` pattern left
in that function (the certificate search still has its own raw pattern,
fixed separately in item 3) and the file stays LF-only.
---

## Daily upgrade — 2026-11-30 (IST): certificate page hides the empty "hours" value

`renderCert` in `certificate.html` printed `| N hours` unconditionally,
so the public `?code=` view (duration unknown, `null`) showed
"Instructor: … |  hours". The hours part is now rendered only when the
duration is known and over zero.

Test: scratch-DB smoke test (port 8178,
`hidden_files/test_learnhub_2026-11-30_item2.py`) — 10 checks: health
ok, `GET /certificate.html` serves 200, the old unconditional hours line
is gone and the new conditional is present, a Node render of the shipped
page with `duration_hours: null` shows the instructor with no dangling
"| hours", with `12` shows "| 12 hours", with `0` shows no hours, the
snapshot touches no `backend/app.py`, and the file stays LF-only.

---

## Daily upgrade — 2026-12-01 (IST): admin certificate search treats wildcards literally

The admin certificate search (`GET /api/admin/certificates?q=`)
interpolated the raw query into `LIKE` patterns on all four searched
columns, so `%`/`_` acted as wildcards. It now escapes them with the
shared `_like_escape` helper and `ESCAPE '\'`, making admin searches
literal.

Test: scratch-DB smoke test (port 8179,
`hidden_files/test_learnhub_2026-12-01_item3.py`) — 16 checks: health
ok, 2 users registered and 2 probe certificates seeded (one with code
`LH-100%_TEST`), search `100%` returns only that certificate, a bare
`%` returns only it (not the whole table), search `_` matches literally,
search `PLAIN` still finds the other certificate, the unfiltered list
returns both, searching the full code works, the source uses
`_like_escape` with `ESCAPE` on all four columns in
`api_admin_certificates` with no raw `f"%{q.lower()}%"` pattern left,
the admin-user fix from item 1 is still present, and the file stays
LF-only.


---

## Daily upgrade — 2026-12-01 (IST): completed lessons stay marked as completed (LH4)

The course page rendered every lesson with an active "Mark as complete"
button even after a reload, because `GET /api/courses/:id/lessons`
carried no completion state — a finished lesson looked unfinished and
could be clicked again. Each lesson now carries `completed` (true when
the signed-in learner has a `lesson_progress` row for it; false for
anonymous callers, via the optional `_auth_user()` so guests still get
the plain list), and `course-details.html` renders a disabled
"Completed" button for those lessons — the same state the page already
sets right after a successful click. The tasks endpoint already carried
a per-lesson `completed` flag; lessons now match it.

Test: `test_learnhub_2026-12-01_item4.py` — scratch-DB smoke test.
**22/22** checks passed: seed runs, health ok, register + demo-OTP
verify yields a token, seeded courses list, the course has lessons,
anonymous callers see `completed: false` throughout, completing the
first lesson via the API returns 200, the signed-in list then shows
it `true` and the rest `false` with the flag present on every lesson,
anonymous callers still see all `false`, the source sets
`lesson["completed"]` from `lesson_progress` via the optional
`_auth_user()`, and the real button expression rendered in Node
gives a disabled "Completed" button for a finished lesson and a
"Mark as complete" button with `data-lesson-id` otherwise.


---

## Daily upgrade — 2026-12-03 (IST): enrollment cap — max_seats (LH1)

Courses can now cap enrolments: `courses.max_seats` (NULL = unlimited,
1–10000 when set; admin create/update validate it). Both course payloads
(`GET /api/courses` list and `GET /api/courses/:id`) report `seats_left`
(null when uncapped, 0 when full). The cap is enforced twice: adding a
full course to the cart returns 409, and verifying a payment for a course
that filled up after checkout returns 409 while the payment stays
pending — so enrolment can never exceed the cap. The course page shows
"Only N seats left" when 5 or fewer remain and a disabled "Course full"
button at 0. Old databases gain the column on startup via
`_migrate_schema` (same additive pattern as `is_preview`).

Test: `test_learnhub_2026-12-03_item1.py` — scratch-DB smoke test (port 8185). **49/49** checks passed: seed runs, health ok, two users register + demo-OTP verify, admin create rejects max_seats 0/-3/'abc'/10001/true with 400, capped course created with max_seats=1 and uncapped with null, single-course and list payloads report seats_left 1 / null, user A enrols through cart -> checkout -> payment verify and seats_left drops to 0, user B's cart-add then returns 409, the verify race (B checks out while a seat is free, A takes it, B's verify returns 409 and the payment stays pending) passes, admin update raises the cap 1->2 (seats_left 1, B can add to cart) and rejects 0, the uncapped course still enrols fine with seats_left null, and the real seats block from course-details.html rendered in Node gives a disabled 'Course full' button at 0 seats, 'Only 1 seat left' / 'Only 3 seats left' below the threshold, and no line for unlimited or legacy courses.


---

## Daily upgrade — 2026-12-03 (IST): course waitlist (LH2)

When a capped course fills up, learners can now join its waitlist
instead of watching a dead "Course full" button: `POST /api/waitlist`
(201 with the 1-based queue `position`; 400 while seats are still
available, 409 when already enrolled or already waiting),
`GET /api/waitlist` (my entries with position), `DELETE
/api/waitlist/:courseId` (leave; 404 when not on it). Unenrolling
frees the seat and notifies the first person in line in-app
(`waitlist_seat` notification linking back to the course page). The
course page shows the waitlist box only while the course is full:
"Join waitlist" for guests (sign-in prompt when logged out), "You're
#N on the waitlist" + Leave once joined. Builds on LH1's cap — joining
is refused unless the course is actually full.

Test: `test_learnhub_2026-12-03_item2.py` — scratch-DB smoke test (port 8186). **39/39** checks passed: seed runs, health ok, three users register + demo-OTP verify, unauthenticated waitlist is 401, joining while seats are free is 400, unknown course 404, bad course_id 400, user A enrols and the course fills, B joins at position 1 and C at position 2, re-join and enrolled-join both 409, GET shows each user's position and the course title, B leaves (C moves to 1), leaving again is 404, B re-joins at 2, A unenrolling notifies only C (first in line, link back to the course) and not B, C enrolling into the freed seat removes C from the waitlist and B becomes position 1, and the real boxHtml from course-details.html rendered in Node shows the sign-in prompt to guests, a Join button to signed-in non-waiters, and '#2 on the waitlist' + Leave to a waiter.


---

## Daily upgrade — 2026-12-03 (IST): paginated course reviews (LH3)

`GET /api/courses/:id/reviews` used to return every review in one
unbounded list. It now paginates (`?page=` & `?per_page=`, default 20,
capped at 50) and returns `total/page/per_page/pages`, and the
signed-in caller's own review rides along as `my_review` so the
course page's edit/delete form still works when that review sits on a
later page. The course page loads page 1 and shows a "Show more
reviews" button while pages remain; the average and count already came
from `GET /api/courses/:id` (`avg_rating`/`review_count`), so paging
cannot skew them.

Test: `test_learnhub_2026-12-03_item3.py` — scratch-DB smoke test (port 8187). **32/32** checks passed: seed runs, health ok, a user registers + verifies OTP, enrols and posts a review via the API, 25 newer reviews are seeded directly (ratings 1–5, sum 75), the default page returns 20 of 26 newest-first with pages=2, the user's own (oldest) review is absent from page 1 but rides along as my_review for the signed-in caller (null for guests), page 2 returns the remaining 6 including it, per_page=5 gives 6 pages, per_page=100 caps at 50, page 99 is empty with pages still 2, page=0 clamps to 1, bad page/per_page fall back to 1/20, unknown course is 404, the course payload reports review_count 26 and avg_rating 3.08, and the real reviewCard from course-details.html rendered in Node marks the own review with 'Your review' + Edit/Delete and leaves other reviews plain.

---

## Daily upgrade — 2026-12-05 (IST): paginated lesson discussions

`GET /api/lessons/:id/discussions` used to return the lesson's whole
discussion history unbounded. It now paginates top-level questions
(`?page=`/`?per_page=`, default 20, cap 50, newest first) with
`total/page/per_page/pages`; replies ride with their question. The
lesson page shows "Show more questions" while pages remain, and its
submit handlers bind once so re-renders cannot double-post.

Test: `test_learnhub_2026-12-05_item1.py` — scratch-DB smoke test
(port 8191). **19/19** checks passed: seed runs, health ok, 25
questions + 3 replies seeded on a preview lesson, default page
reports total 25 (questions, not replies) / pages 2 / per_page 20
with 20 newest-first questions (Q25..Q6), Q25's reply rides along,
no reply leaks top-level, page 2 returns Q5..Q1 with Q1's replies
oldest-first, page 99 is empty with pages still 2, per_page=5 gives
5 pages, per_page=100 caps at 50, page=0/bad per_page fall back to
1/20, unknown lesson is 404, the lesson page uses
`getDiscussionsPage` with bind-once guards, and the real
`renderDiscussions` in Node shows question + reply + show-more on
page 1 of 2 and no show-more button on the last page.

---

## Daily upgrade — 2026-12-05 (IST): non-string JSON fields get a clean 400

Text fields across the learner-facing endpoints were `.strip()`ed
without a type check, so a numeric/list/object value crashed the
handler; review ratings accepted `true` as 1 star and truncated
`4.5` to 4. `_text_field` / `_rating_value` helpers now reject
wrong-typed values with a 400 JSON error on register, login, OTP
request/verify, contact, tutor, review add/update, discussion
post/reply, lesson notes, personal notes and admin announcements.

Test: `test_learnhub_2026-12-05_item2.py` — scratch-DB smoke test
(port 8192). **35/35** checks passed: seed runs, health ok, numeric
name / list password / non-object body on register, numeric email on
login and OTP request, list email on OTP verify, numeric contact
message and tutor message all 400 with a JSON error, valid contact
and register still 201, OTP verify issues a token, review rating
`true`/`4.5`/`"five"` and numeric comment 400, digit-string rating
`"5"` still 201, review update rating `3.5` and list comment 400
while a valid update is 200, numeric discussion body and object
reply body 400 with a valid question 201, numeric lesson note 400,
personal-note numeric title / list body / non-object body 400 with
valid create 201, update with numeric or null body 400 with valid
update 200, numeric announcement title 400 with valid announcement
201, and item 1's discussion pagination still intact.

---

## Daily upgrade — 2026-12-05 (IST): lazy course-card images, eager detail hero

Every course image loaded eagerly with no `loading` attribute. Card
images (`script.js` `courseCard`, My Courses, both Wishlist
templates) are now `loading="lazy" decoding="async"`; the
course-detail hero is `loading="eager" fetchpriority="high"
decoding="async"`.

Test: `test_learnhub_2026-12-05_item3.py` — scratch-DB smoke test
(port 8193). **14/14** checks passed: seed runs, health ok,
`script.js` / `course-details.html` / `my-courses.html` /
`wishlist.html` all serve 200 carrying the new attributes, all 5
`<img>` sites in the snapshot are covered, `wishlist.html` stays
CRLF-only with both templates lazy, the real `courseCard` rendered
in Node carries `loading="lazy" decoding="async"` with src/alt
intact, and items 1–2 spot-checks (discussion pagination fields,
numeric tutor message 400, courses list) still pass.

- 2026-12-06: static files now send ETag + Last-Modified + Cache-Control (HTML no-cache, css/js/images/fonts public max-age=3600) and answer 304 to If-None-Match / If-Modified-Since revalidation.

- 2026-12-06: admin course/lesson editors reject non-string JSON text fields (title, level, description, category, instructor, image_url, content_url/body/content) with a clean 400 via _clean_text instead of crashing .strip() into a 500.

- 2026-12-06: prefers-reduced-motion CSS block in style.css — animations/transitions collapse to instant and smooth scrolling is disabled for learners who request reduced motion.

- 2026-12-28: skip-link + main landmark (id=main-content, tabindex=-1) on the 5 public pages (index, courses, about, contact, faq); focus-visible styling in style.css, matching ShopEase.

- 2026-12-28: gzip compression for JSON API responses and static text assets (Accept-Encoding aware, 512-byte floor, Vary header), matching ShopEase.

- 2026-12-28: canonical links on courses/about/contact/faq plus meta description and og:title/description/type on about/contact/faq, matching the homepage; stops query-string variants being indexed as duplicates.

- 2026-12-30: skip-to-content link + `id="main-content"` main
  landmark on 10 app/content pages (dashboard, lesson, notes,
  certificate, exam, announcements, learning-paths, instructors,
  help, admin) — keyboard users jump past the header, matching
  the public pages. Reuses the existing .skip-link CSS.
- 2026-12-30: robots.txt now Disallows the API and 16 private/app
  pages (admin, super-admin, dashboard, my-courses, lesson, notes,
  certificate, exam, cart, checkout, payment-success, profile,
  wishlist, login, register); sitemap.xml lists the 11 public
  pages instead of only the homepage.
- 2026-12-30: 429 responses send Retry-After — login lock reports
  the exact seconds left on the block, OTP hourly cap sends 3600
  (via _err/_json retry_after), so clients back off correctly.

- 2026-12-31: skip-to-content link + <main id="main-content">
  wrapper on cart, checkout, my-courses, wishlist and profile
  (pages that had no main landmark) — keyboard users jump past
  the header; reuses existing .skip-link CSS.
- 2026-12-31: same skip-link + main wrapper on course-details,
  search, login, register and payment-success — every fetched
  page now has a skip link and a main landmark.
- 2026-12-31: <meta name="robots" content="noindex, nofollow">
  on 14 private/app pages (dashboard, my-courses, lesson, notes,
  certificate, exam, cart, checkout, profile, wishlist,
  payment-success, admin, login, register), matching robots.txt
  Disallow so crawlers that ignore robots still drop them.

- 2027-01-01: flagship-track fallback card in script.js now escapes
  course title/description and the track label via new lhEscapeHtml()
  and coerces the course id to a number before innerHTML — the last
  unescaped catalog interpolation on the homepage (stored-XSS guard).

- 2027-01-02: skip-to-content link + <main id="main-content">
  on terms.html and privacy-policy.html — verified live that these
  were the last two public pages without them (courses/about/
  contact/faq/index already had both); reuses existing .skip-link
  CSS, no noindex (public pages stay indexable).
