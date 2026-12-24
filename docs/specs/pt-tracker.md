# PT Tracker

> Human designer: <f3 name> (@JeffHugDev)

## 1. Summary

PT Tracker lets a region publish physical-training tests and lets any PAX
record and correct their own performance against them in Slack. A **PT Test**
is the identity a region owns. A **PT Test Version** is one complete workout
definition: the instructions a PAX follows plus the metrics they record. Once
published, a version never changes, so every recorded **Result** stays
comparable to the definition it was recorded against. An AO may **adopt** one
published version as its official test, and the nation, a region or an AO may
keep **favorites** for quick access. Neither adoption nor favorites limits what
a PAX can find or record: every published version in every region is open to
every signed-in PAX.

## 2. Context & links

- Apps affected: api, slackbot, and the shared PostgreSQL schema and Python
  models.
- Key code:
  - Procedure tiers, delegation opt-in and `permissionProcedure`:
    [`packages/api/src/shared.ts`](../../packages/api/src/shared.ts)
  - Calls made for a Slack user:
    [`packages/api/src/acting-user.ts`](../../packages/api/src/acting-user.ts)
    and [ADR 0006](../adr/0006-first-party-app-acts-for-a-user.md)
  - Permissions and the role map:
    [`packages/shared/src/app/permissions.ts`](../../packages/shared/src/app/permissions.ts),
    [ADR 0002](../adr/0002-permission-based-authorization.md) and
    [ADR 0008](../adr/0008-positions-grant-permissions.md)
  - The bot's API client and its `acting-user-id` header:
    [`apps/slackbot/infrastructure/api_client/client.py`](../../apps/slackbot/infrastructure/api_client/client.py)
  - Slack identity resolution (`get_user`):
    [`apps/slackbot/utilities/helper_functions.py`](../../apps/slackbot/utilities/helper_functions.py)
  - Slack routing:
    [`apps/slackbot/utilities/routing.py`](../../apps/slackbot/utilities/routing.py)
  - Schema: [Drizzle](../../packages/db/drizzle/schema.ts) and
    [Python models](../../packages/db-python/f3_data_models/models.py)
- Data contract:
  - `pt_tests`: id, display name, owner org (a region).
  - `pt_test_versions`: id, test, version number, instructions, optional time
    cap in seconds, ordered metric definitions (JSONB), `created_by_user_id`,
    `created_at`, `updated_at`, `published_by_user_id`, `published_at`. A
    version with no `published_at` is the test's draft.
  - `pt_test_adoptions`: the AO and the adopted version, one row per AO.
  - `pt_test_favorites`: org and test, unique per pair.
  - `pt_results`: id, PAX, version, `performed_on`, nullable
    `performed_at_org_id`, `did_not_finish`, `modified`, optional notes, values
    (JSONB keyed by metric key), a client submission id, `created_at`,
    `updated_at`.
- Metric definition: a `key` unique within its version, `label`, `type`,
  `unit`, `required`, and `improvementDirection` (`higher`, `lower` or null).
  Exercises, rounds, fixed work and time windows belong in the instructions; a
  metric exists only for a value the PAX records.

  | Type       | Allowed storage units       | Stored value                |
  | ---------- | --------------------------- | --------------------------- |
  | `duration` | `s`                         | Nonnegative integer seconds |
  | `count`    | `count`                     | Nonnegative integer         |
  | `weight`   | `lb`, `kg`                  | Nonnegative decimal         |
  | `distance` | `m`, `km`, `mi`, `ft`, `yd` | Nonnegative decimal         |

## 3. User stories

- As a region admin, I want to define and publish a PT test once so that PAX
  everywhere record it against the same definition.
- As a region admin, I want to publish an improved version without disturbing
  earlier results or any AO that adopted the earlier version.
- As a Site Q, I want to choose my AO's official test and keep a short list of
  favorites so that my PAX find the right test quickly.
- As a PAX, I want to find any published test, record my result, including an
  attempt from an earlier day, and correct my own entries later.
- As a PAX visiting another region, I want to record where I performed a test
  without my home region or my AO's adoption deciding it for me.

## 4. Acceptance criteria (testable, non-contradictory)

### Tests and versions

- **AC-1 — Create:** GIVEN a caller with `pt_tests.manage` on a region WHEN they
  create a PT Test for that region THEN a test owned by the region and one empty
  draft version numbered 1 are saved, and the draft records the caller as
  `created_by_user_id`. A request naming an owner org that is not an active
  region fails with `BAD_REQUEST`.
- **AC-2 — One draft:** GIVEN a test that already has a draft WHEN anyone
  creates another draft for it THEN the call fails with `CONFLICT` and the
  existing draft is unchanged, including when two creations race.
- **AC-3 — Next draft:** GIVEN a test whose latest published version is N WHEN
  a manager starts a new draft THEN the draft is numbered N + 1 and copies
  version N's instructions, time cap and metric definitions.
- **AC-4 — Edit drafts only:** GIVEN a manager of the owner region WHEN they
  change a draft's instructions, time cap or metrics THEN the change is saved.
  Any other manager of that region can continue the same draft. A change to a
  published version fails with `CONFLICT` and nothing is written.
- **AC-5 — Publish:** GIVEN a complete, valid draft WHEN a manager of the owner
  region publishes it THEN `published_by_user_id` and `published_at` are set and
  it becomes the test's latest published version. Complete means non-empty
  instructions of at most 3,000 characters, between 1 and 40 metric
  definitions, and every definition valid under AC-6. Publishing an invalid or
  incomplete draft fails with `BAD_REQUEST` and the draft stays a draft.
- **AC-6 — Metric definitions:** GIVEN a draft's metric definitions WHEN they
  are saved THEN each needs a key matching `^[a-z][a-z0-9_]{0,39}$`, a label of
  1 to 75 characters, a type and unit allowed by the table in section 2, a
  boolean `required`, and an `improvementDirection` key whose value is
  `higher`, `lower` or null. A duplicate key, a unit not allowed for its type
  (`lb` for a distance, for example), or a missing field fails with
  `BAD_REQUEST`. No version-level primary metric, ranking or composite score
  exists.
- **AC-7 — Immutable history:** GIVEN version 1 with results and an AO adoption
  WHEN version 2 is published THEN every version-1 result, its values and units,
  and the AO's adoption of version 1 are unchanged.
- **AC-8 — Labels do not rewrite results:** GIVEN a published metric
  `elapsed_time` labelled "Time" with a recorded value of 1042 WHEN a new draft
  relabels it "Finish time" and is published THEN the earlier result still
  references the earlier version, keeps 1042 under `elapsed_time`, and shows the
  label "Time".
- **AC-9 — Draft visibility:** GIVEN a test whose only version is a draft WHEN a
  PAX without management authority over the owner region searches, browses
  favorites or reads the test THEN the test and its draft are not returned. A
  draft of version N + 1 never appears in a version picker.
- **AC-10 — Authority, not authorship:** GIVEN the author of a draft who has
  since lost every relevant admin grant WHEN they read, edit or publish it THEN
  the call fails with `UNAUTHORIZED`. Authority is checked when the draft is
  read and again when a change is submitted.
- **AC-11 — Display name:** GIVEN a manager of the owner region WHEN they rename
  a PT Test THEN the new name shows for every version and result of that test.

### Discovery

- **AC-12 — Global catalog:** GIVEN a published version owned by any region
  WHEN a signed-in PAX from any other region searches by test name THEN the test
  is returned with its latest published version number.
- **AC-13 — Favorites lists:** GIVEN favorites saved on the PAX's AO, region and
  the nation WHEN the PAX opens the test picker THEN they can browse each list
  separately or search every published test. Only tests with a published
  version are listed, and no list includes another org's favorites.
- **AC-14 — Default version:** GIVEN the PAX picks a test WHEN the recording
  form opens THEN it preselects the version the suggested AO (AC-21) has adopted
  if that adoption is a version of the picked test, and otherwise the test's
  latest published version. The selected version's number is always shown, and
  the PAX can switch to any published version of the test.
- **AC-15 — Displayed version is saved:** GIVEN the form shows version N WHEN
  version N + 1 is published before the PAX submits THEN the result is saved
  against version N.

### Adoption and favorites

- **AC-16 — Adopt:** GIVEN a caller with `pt_ao.manage` on an AO WHEN they adopt
  a published version of any region's test THEN that AO's single adoption row
  points at that version, replacing any earlier adoption. Adopting a draft or an
  unknown version fails with `NOT_FOUND`. Adopting needs no authority over the
  test's owner region.
- **AC-17 — Clear adoption:** GIVEN an AO with an adoption WHEN a caller with
  `pt_ao.manage` on that AO clears it THEN the AO has no official test, and
  results recorded against the previously adopted version are unchanged and
  can still be recorded.
- **AC-18 — Favorites:** GIVEN a caller with `pt_tests.manage` on a region, or
  `pt_ao.manage` on an AO, WHEN they add or remove a favorite test for that org
  THEN the org's list changes, and adding a test already listed changes
  nothing. A favorite references the test, not a version.
- **AC-19 — No cascade:** GIVEN a region's adoption-free favorites and an AO
  adoption WHEN a child AO, another AO or a sibling region is read THEN none of
  those lists or adoptions appear on it, and neither grants anyone access to
  anything.

### Recording and editing results

- **AC-20 — Record own result:** GIVEN a signed-in PAX WHEN they submit a result
  for a published version THEN it is saved with the PAX as owner, a new id, and
  `performed_on` taken from the form. A date in the past is accepted. A date
  later than the day after the API's current UTC date fails with
  `BAD_REQUEST`. The PAX is always the session's user, never a value from the
  request body.
- **AC-21 — Location suggestion:** GIVEN the recording form WHEN it opens from a
  channel whose AO is in the workspace's region THEN the location defaults to
  that AO. Opened elsewhere in a workspace bound to one region, it defaults to
  that region. Otherwise it starts blank. The location stays visible and
  editable, offering the region's active AOs, the region itself and "None /
  independent". The workspace suggests a location and never restricts which
  tests can be recorded.
- **AC-22 — Location validation:** GIVEN a submitted `performed_at_org_id` WHEN
  it is new or changed THEN it must be an active AO or region with active
  ancestors, or the call fails with `BAD_REQUEST`. Choosing "None / independent"
  or clearing the field saves NULL.
- **AC-23 — Value validation:** GIVEN a submitted result WHEN it is validated
  against its version THEN an unknown key, a negative or non-finite value, a
  fractional count or duration, or a missing required value fails with
  `BAD_REQUEST`. Zero is a value; an omitted metric is absent and is never
  stored as zero.
- **AC-24 — Duration entry:** GIVEN a duration metric WHEN the PAX enters
  `17:22`, `1042` or `0:17:22` THEN the value stored is 1042 seconds, and it is
  shown back as `17:22`. Any other format fails with a message naming the
  accepted formats.
- **AC-25 — Units:** GIVEN a weight or distance metric WHEN the form, the
  confirmation, the edit form and the history show it THEN each shows the
  version's storage unit, and the entered number is stored in that unit without
  conversion. Displayed decimals may be rounded; the stored value is not.
- **AC-26 — DNF:** GIVEN a version with or without a time cap WHEN the PAX marks
  the attempt did-not-finish THEN required metrics may be omitted, while any
  value supplied is still validated under AC-23. `modified` is independent of
  DNF.
- **AC-27 — Notes:** GIVEN the recording form WHEN it shows the notes field THEN
  it states that every signed-in F3 member can read notes. Notes are optional,
  at most 3,000 characters.
- **AC-28 — Attempts are separate:** GIVEN a PAX who saves two attempts of the
  same version on the same date WHEN both are submitted THEN two results with
  distinct ids exist. No uniqueness applies to PAX, version and date.
- **AC-29 — Retried submission:** GIVEN a recording form submitted twice with
  the same submission id WHEN the second request arrives THEN no second result
  is created. A second request with the same submission id and a different
  payload fails with `CONFLICT`. Each new form gets a new submission id.
- **AC-30 — Edit own result:** GIVEN a PAX's own result WHEN they edit its date,
  values, DNF, modified flag, notes or location THEN the same result id is
  updated, `created_at` is kept, `updated_at` is set, and the values are
  validated against the result's original version. The version and owner cannot
  be changed. A metric the PAX did not change keeps its stored value exactly.
- **AC-31 — Location kept on edit:** GIVEN a result saved with a location WHEN
  its owner edits it from another workspace THEN the saved location is kept
  unless the owner changes it, and an unchanged location is not revalidated.
- **AC-32 — Others cannot edit:** GIVEN a result WHEN anyone other than its owner
  edits it, including an admin of every org involved, THEN the call fails with
  `UNAUTHORIZED` and nothing changes.
- **AC-33 — No deletion:** GIVEN any result THEN no endpoint or Slack action
  deletes it.
- **AC-34 — History:** GIVEN a PAX with results WHEN they open their history
  THEN it lists their results newest first by `performed_on`, then
  `created_at`, then id, 20 per page. Each row shows the test name, version
  number, date and a value summary, so same-day attempts can be told apart. A
  row opens that result's edit form.

### Reading

- **AC-35 — Member reads:** GIVEN any signed-in person WHEN they read a published
  version or another PAX's results THEN they are returned, notes included. The
  response contains no email, phone or other PII.
- **AC-36 — Unauthenticated and bare-key reads:** GIVEN no credential, or an API
  key with no acting user WHEN it reads results THEN the call fails with
  `UNAUTHORIZED`.

### Slack and delegation

- **AC-37 — Every PT call names the person:** GIVEN the Slackbot WHEN it calls
  any PT Tracker endpoint, including a read THEN it sends the `acting-user-id`
  header set to the F3 user linked to the Slack user Slack authenticated on that
  interaction.
- **AC-38 — Delegation disabled:** GIVEN the bot running with
  `F3_API_ACT_FOR_USERS` unset or false WHEN a PAX opens PT Tracker THEN the bot
  makes no PT Tracker API call and shows a message that PT Tracker is
  unavailable.
- **AC-39 — Bare keys are refused:** GIVEN an API key without an acting user,
  even one holding `admin` on the nation, WHEN it calls any PT Tracker endpoint
  THEN the call fails with `UNAUTHORIZED` and nothing is written.
- **AC-40 — Unlinked Slack user:** GIVEN a Slack user with no linked F3 user
  WHEN they open PT Tracker THEN the bot shows an error and makes no API call.
- **AC-41 — Re-check at submit:** GIVEN a modal opened while the caller had
  authority WHEN the caller loses it before submitting THEN the submission fails
  and the bot shows the API's refusal rather than a success message.
- **AC-42 — Text is escaped:** GIVEN instructions, labels, names or notes
  containing `<!channel>`, `<@U…>` or other Slack control sequences WHEN the bot
  shows them THEN they render as literal text and notify no one.
- **AC-43 — Entry points:** GIVEN a Slack user WHEN they run `/pt-tracker` THEN
  they can pick a test, record a result and open their history. GIVEN a region
  admin WHEN they open `/f3-nation-settings` THEN a PT Tracker option lets them
  create and edit tests, publish drafts, and manage region and AO favorites and
  AO adoptions.

### Workout fixtures

- **AC-44 — Fixtures validate and render:** GIVEN versions defined for Early
  Herd, Swoll City, A Quiet Place, Dancing With Wolves, Knight School, Iron
  Lock, Eagles Nest and Murph WHEN each is validated and its recording form
  rendered THEN each passes validation and its form stays within Slack's
  100-block modal limit.
- **AC-45 — Murph:** GIVEN Murph WHEN its recording form renders THEN it asks for
  exactly one metric, `elapsed_time`: a required duration in seconds with
  `improvementDirection` `lower`.
- **AC-46 — Fixed windows are instructions:** GIVEN Dancing With Wolves WHEN its
  recording form renders THEN it asks for the ruck time, hand-release merkins,
  squats and carry time, and does not ask for the two-minute windows, which
  appear only in the instructions.
- **AC-47 — Mixed directions:** GIVEN a mile-run metric with direction `lower`
  and a weighted-hold metric with direction `higher`, both durations in seconds
  WHEN results for each are read back THEN each keeps its own direction and no
  overall winner is computed.

## 5. Roles & authorization (RBAC)

Two permissions are added to the role map and included only in `admin`:
`pt_tests.manage` (create and rename tests, edit and publish drafts, manage
region favorites) and `pt_ao.manage` (an AO's adoption and favorites). Grants
apply to the org they are held on and everything beneath it. Editors do not
hold either.

Every PT Tracker endpoint requires a person: a user session, a user access
token, or an API-key call naming an acting user (ADR 0006), and every one opts
in to delegated calls. Endpoints without an org to check (recording, editing
and reading results, and reading the catalog) require the delegation to be
granted on the root org. Management endpoints use
`permissionProcedure(...)` and call `ctx.assertPermissionsOnOrg` with the org
of the row fetched from the database: the test's owner region for test and
draft changes, and the target region or AO for favorites and adoptions.

Site Qs receive `pt_ao.manage` through the Site Q position on the AO they hold
it on, as ADR 0008 decides. Site Q adoption and favorite changes ship only
together with position-based permissions, and only once tests cover both the
`permissionProcedure` gate and the target-org check for a delegated Site Q.

| Action                              | Allowed                                                                               | Explicitly denied                                                                                                                       |
| ----------------------------------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Create a test for a region          | `pt_tests.manage` on the region or an ancestor                                        | Editors; sibling-region admins; Site Qs; bare keys                                                                                      |
| Read, edit or publish a draft       | `pt_tests.manage` on the owner region or an ancestor, checked at read and at submit   | The author after losing that grant; every other PAX; bare keys                                                                          |
| Rename a test                       | `pt_tests.manage` on the owner region or an ancestor                                  | Everyone else                                                                                                                           |
| Region favorites                    | `pt_tests.manage` on that region or an ancestor                                       | Site Qs; editors; other regions' admins                                                                                                 |
| AO adoption and favorites           | `pt_ao.manage` on that AO, from a region admin, an ancestor admin, or the AO's Site Q | A Site Q of a sibling AO; a former Site Q; editors acting only as editors; the test's owner region acting without authority over the AO |
| Nation favorites                    | `pt_tests.manage` on the nation (no Slack UI)                                         | Everyone else                                                                                                                           |
| Read published versions and results | Any signed-in person                                                                  | Unauthenticated callers; bare keys                                                                                                      |
| Record a result                     | Any signed-in person, for themselves only                                             | Recording for another PAX; bare keys                                                                                                    |
| Edit a result                       | Its owner                                                                             | Every other person, admins included; bare keys                                                                                          |
| Delete a result                     | No one                                                                                | Everyone                                                                                                                                |

## 6. Out of scope / non-goals

- Retiring versions, transferring ownership, test ownership by orgs other than
  regions, and Slack authoring for orgs above a region.
- Notifying adopters that a newer version exists.
- Recording on another PAX's behalf, and deleting results.
- Calculated metrics, composite scores, a primary metric, rankings,
  leaderboards and automated comparisons between results.
- Converting entered units, and structured exercise definitions.
- Challenges, achievements, links to workouts or attendance, and any web UI.
- Reporting views and analytics exports.
- Proposing a version for another region's test.

## 7. Critical-path test cases

- Publishing version 2 leaves version-1 results and an AO's version-1 adoption
  intact; an AO with no adoption defaults to version 2; draft version 3 never
  appears in a picker.
- Entering `17:22` stores 1042 seconds, and relabelling the metric in a new
  version leaves that result unchanged.
- Two attempts on the same date: editing the first leaves the second unchanged;
  another PAX, even an admin, cannot edit either; a retried submission leaves
  exactly two rows.
- DNF without a time cap saves with required metrics omitted and rejects an
  invalid supplied value.
- A Site Q manages their own AO's adoption and favorites and is refused on a
  sibling AO, on publishing, and after removal; an editor and a bare key are
  refused; an ancestor admin can publish; a former author is refused.
- A PAX in another region records a published test, and their Site Q adopts it
  without gaining access to edit it or to see its drafts.
- Opening the form from Quiet Place's channel, elsewhere in the Wolf Pax
  workspace, and in an unresolved workspace suggests the AO, the region and
  blank; clearing saves NULL; editing from another workspace keeps the
  location.
- All eight workout fixtures validate and render, and a seeded test can be
  picked, recorded, read back in history and corrected in the development
  workspace.

## 8. Observability

- API events via `@acme/logger`: `api.pt_tracker.test_created`,
  `api.pt_tracker.version_published`, `api.pt_tracker.adoption_changed`,
  `api.pt_tracker.result_created`, `api.pt_tracker.result_updated`,
  `api.pt_tracker.result_replayed` and `api.pt_tracker.auth_denied`, with ids
  only: test, version, result, org, acting user and API key.
- Slackbot events: `slack.pt_tracker.form_opened`,
  `slack.pt_tracker.delegation_disabled` and
  `slack.pt_tracker.submit_failed`, with ids and error type only.
- Never log notes, metric values, names or Slack message text.
