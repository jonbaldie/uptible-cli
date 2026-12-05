# Exploratory testing: uptible-cli (2026-12-05)

AFK exploratory pass against the installed CLI 0.1.1 at `origin/main` 7691d13,
driven through the supported interface (`uptible` subprocesses) against the
loopback synthetic service from `tests/test_cli.py`. Python 3.14, macOS.
Evidence (drivers + logs) was kept in the run's scratch directory
(`$TMPDIR/et.oLdvAO`); the reproductions below are self-contained.

## Install and verification method

The CLI was installed in a scratch venv with the project's locked runtime
inputs — `pip install --require-hashes -r scripts/runtime-requirements.txt`
(keyring 25.7.0, filelock 4.2.10) followed by `pip install --no-deps .` —
and both exploration drivers were rerun under those locked dependencies
with identical results (94 checks pass; the only failures are #41 and the
PR #38 browser-output behavior). The CI gate `python3
scripts/verify-artifact.py <empty dir>` was run on the published tip
(`f7fa4aa`, exit 0), which builds the wheel/sdist twice from the commit and
runs the full synthetic suite (120 + 6 + 7 tests, OK) plus negative
controls; report-only amendments after that point do not change artifact
input contents (commit timestamps may still change output hashes via
`SOURCE_DATE_EPOCH`). All run scratch directories (venvs, pip caches, credential
fixtures, logs) were removed at the end of the run; this report and the
filed issues are the preserved record.

Deviation notes: (1) the first driver draft was briefly written to
`/private/tmp` and then moved into the scratch directory and removed from
`/private/tmp` before any check ran; all reported results come from runs
inside the scratch directory. (2) During the independent-review step, two
scratch-path pointer files (`/tmp/et-scratch-path.txt`,
`/tmp/et-scratch2.txt`) were written outside the scratch directory; both
were removed, and the review was rerun with all of its temporary files
(venv, fixtures, verdict) kept inside a fresh `mktemp` scratch directory
(`$TMPDIR/et.F1GavX`), returning a clean PASS (see Independent review).
Importing the test server also created gitignored `__pycache__` directories
under `tests/`/`src/`, which were removed, leaving the checkout clean.

## Journeys exercised

### J1 — Connect, inspect, hand off, disconnect (Explored)

Ordinary path: `auth status` (not connected) → `auth login` with an explicit
browser driver → credential file created mode `0600` → `auth status` →
`account show` → second `auth login` refused (`already_connected`, file
unchanged) → browser handoffs (`account settings/security/onboarding/
confirm-email`, `installation open`, `billing checkout/open/receipts`,
`notifications preview`) all returning `completed: false`,
`account_binding_verified: false` with correct fixed URLs →
`account update --email` sending `POST /api/v1/account/email-change` and
returning `confirmation_required` / `email_changed: false` →
`auth logout` (revoked, file removed) → re-login → `auth logout --local`.
Variations: login denial (`authorization_denied`) and wrong callback state
(`state_mismatch`) both leave no credential file; `auth login --add` with no
permission flags fails `permissions_required` (exit 2).

### J2 — Notifications, leads, events, billing, stats (Explored)

Login with all opt-in scopes, then: create (draft and `--state draft`)
with idempotency key; host-appearance creation gated on the contract probe
(1.2.0 proceeds, 1.1.0 stops with `unsupported_server_contract` and sends no
write; omitting the flag needs no probe); edit with stale revision → HTTP
409; edit with current revision; activate/deactivate/archive/restore; list
with `--after`, `--before`, `--archived` (and `--after`+`--before` rejected
as mutually exclusive); `notifications delete` without `--yes` refused,
with `--yes` returning `{"deleted": true, "id": 7}`; leads list with
filters + opaque cursor, leads show, leads delete; events capture/track
returning processed receipts; billing status with both cursors; stats show;
installation show; notification activity. Interactive delete prompt verified
over a pty in both directions (decline → `delete_cancelled`, exit 1).

### J3 — Misuse, configuration, trust boundaries (Explored)

Argument validation boundaries all exit 2 with usage text (documented even
with `--json`): `--limit` 0/101/non-integer, IDs 0/negative, idempotency key
with spaces/`!`/129 chars, session ID empty/129 chars, callback timeout
0/601, `--archived`/`--state` bogus choices. Issuer validation matrix
(non-loopback HTTP, HTTPS with path/query/userinfo, ftp, garbage, bad port,
IPv6) all `invalid_issuer` (exit 2); alternate issuer without `--client-id`
rejected. `--version`, per-command `--help`, `completion bash|zsh`,
`--_complete` queries (commands, subcommands, out-of-range index) behave.
Read retry policy replayed against a raw server: missing `Retry-After` →
one retry; `5`, HTTP-date, and junk values → no retry (matches README).
Expired connection without a refresh credential → `reauthorization_required`
with reconnect commands. Credential-file probes: world-readable file →
`unsafe_storage`; symlinked file → `storage_error`; correct-identity
object missing keys → `client_error` (wrong identity → `wrong_connection`,
`{}` → treated as no connection); truthy non-object JSON → crash (see #41),
while falsy non-object values (`0`, `false`, `null`) are silently treated
as no connection.

## Confirmed bugs (filed)

- #41 — Corrupt (truthy non-object) credential file crashes with an
  `AttributeError` traceback. Replay: `printf '"hello"' > creds && chmod 600
  creds`, then `uptible --json --credential-file creds auth status` →
  traceback, exit 1. Expected a structured `storage_error`. Reproduced
  three times (string, number, array contents). Falsy non-object values
  (`0`, `false`, `null`) do not crash; they are treated as absent.
- #42 — `leads delete` success prints `null` instead of a JSON object,
  contradicting the README output contract and the sibling
  `notifications delete` shape. Replay: (J2 state) `leads delete 7 --yes`
  → stdout exactly `null\n`, exit 0. Reproduced twice, including the pty
  interactive path.

## Known issue linked, not duplicated

- Browser-driver stdout corrupts `--json` output: with a noisy
  `--browser-driver`, `NOISY-STDOUT-MARKER` was appended to stdout after the
  handoff JSON, so stdout no longer parses as one document. This is already
  addressed by open PR #38 ("Keep browser output out of CLI JSON
  responses"); no new issue filed.

## Rejected candidates (evidence explains the behavior)

- `Retry-After` HTTP-date/junk/long values do not retry — documented policy
  in README/DESIGN, replayed and confirmed as designed.
- `already_connected` says "cannot be verified" for opaque (non-JWT)
  tokens — consistent with DESIGN (scopes undeterminable, so no upgrade);
  `auth status`/`account show` still work.
- `--from`/`--until` and empty `--message` are not client-validated — the
  server owns validation (422 field reporting); no user-visible failure
  observed against the contract-shaped synthetic service.

## Unresolved observations (no bug claimed)

- Permission, deletion, and email scopes cannot be added to opaque-token
  connections (by design); recovery messaging could be kinder, but the
  behavior is documented.
- `auth logout` refreshes an expired token first, so a dead refresh forces
  `logout --local` — documented recovery path, observed only in tests.

## Blocked / unexplored

- Real-service login and published install: service/distribution are
  prerelease (no release yet); tracked by issue #24. Out of scope here.
- OS keyring backend: all journeys used `--credential-file`; the macOS
  keyring path was not exercised.
- System browser (used explicit drivers instead) and interactive shell Tab
  insertion (only generation + `--_complete` queries exercised).
- Windows / other platforms.
- The synthetic service is the project's own test double, not the deployed
  service; the pinned contract candidate is unpublished, so deployed
  compatibility is unestablished.

## Independent review

A separate agent reviewed this run after publication and returned
**PASS+NOTES**, replaying both filed bugs live from a fresh install against
the synthetic server and confirming: the report commit and clean tree on
main, no duplicate issues for #41/#42, the PR #38 linkage, the deviation
note, and the blocked-area claims (#24 open, prerelease status, unpublished
contract). Its notes were minor accuracy refinements, addressed above: the
missing-keys behavior depends on identity, falsy non-object credentials are
treated as absent, and a gitignored `tests/__pycache__` (recreated by test
imports) was removed again. After the second deviation above was found, the
review was rerun from scratch (fresh `mktemp` scratch dir, reviewer venv
and fixtures confined to it) and returned a clean **PASS**, again with full
live replays of both bugs and no overclaim/underclaim/misstate found. Both
verdict texts are retained with the run evidence in the scratch
directories.

## Diagnostics appendix (preserved run-log excerpts)

Full driver/install/verify logs lived in the run scratch directory and were
removed during cleanup; these excerpts are the preserved failure
diagnostics. Replay run (locked install: keyring 25.7.0, filelock 4.2.10;
`uptible 0.1.1`): 59 PASS, 2 expected failures:

```text
FAIL  J1 noisy-driver-stdout-clean  stdout_tail='... "url": "http://127.0.0.1:51521/billing"}\nNOISY-DRIVER-STDOUT\n' (PR #38 known)
FAIL  J3 corrupt-creds-no-traceback  exit=1 err='Traceback (most recent call last): ... (BUG #41)
```

`leads delete 7 --yes` replay printed stdout exactly `null\n` (bug #42).
Artifact gate at `759e7e0` (exit 0):

```text
Ran 120 tests in 110.251s / OK (skipped=9)
Ran 6 tests / OK; Ran 7 tests / OK
Verified source 759e7e0a75e5dc9d3ad0bd5c052d477ab2c74c46
941a6e13...  uptible_cli-0.1.1-py3-none-any.whl
72d5a564...  uptible_cli-0.1.1.tar.gz
```

## Usability notes (from the journeys, not bugs)

- The `already_connected` recovery message for opaque tokens reads as if the
  working connection were broken; it would help to say the connection works
  but permissions cannot be inspected.
- Handoff JSON is explicit about unverified browser binding; the
  `next_step` text made the correct follow-up (`account show`) discoverable.
