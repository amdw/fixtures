# Fixtures

## Introduction

This repo generates [Middlesex League](https://www.middlesexchess.com/mcca-for-chess-clubs/middlesex-league) fixture schedules using an [OR-Tools
constraint solver](https://developers.google.com/optimization/cp).

## Setup

Install Python (tested on 3.14) and [uv](https://docs.astral.sh/uv/).

From the root of the repo:

```bash
uv sync --dev
source .venv/bin/activate
```

Alternatively, prefix individual commands with `uv run` (e.g. `uv run python
all_tests.py`) instead of activating the venv — useful in non-interactive
contexts, since the venv already exists once `uv sync --dev` has been run.

## New run setup

Describe the venues, clubs, teams, divisions and constraints in a YAML
specification file named `spec.yaml`, placed inside the run folder you want it
published under (e.g. `runs/2025-26-season/spec.yaml`), then solve it:

```bash
python solve.py runs/2025-26-season/spec.yaml
```

This writes `solution.yaml` next to the spec. Re-running overwrites it in
place, so it's safe to rerun after editing the spec.

Only `spec.yaml` and `solution.yaml` are committed: the report (HTML pages plus
CSV exports) is a build artifact, assembled from that pair under `_site/` on
every GitHub Pages deploy (and gitignored) -- see "Publishing via GitHub Pages"
below. The fixed `spec.yaml` name is what lets the deploy discover each run
folder. To preview the report locally without deploying, run `build_site.py`
(see that section); `report.py` renders a single run's files into a directory
you name, which is mainly useful when iterating on report formatting.

`solve.py` runs the constraint solver and writes its result to a
`solution.yaml` file (canonical, solver-independent) next to the spec,
defaulting the output directory to the spec file's own directory.
`report.py` turns a `solution.yaml` back into the report (HTML and CSV),
reading the original spec alongside it for club/venue/name and excluded-fixture
details that aren't part of the solution itself. Keeping these as two separate
steps (rather than one combined command) means the report can be regenerated
-- e.g. after a formatting change -- without re-running the (comparatively
slow) solver: just rerun the report build against the existing
`solution.yaml`.

`validate.py` checks a `solution.yaml` against a `spec.yaml` without re-solving:

```bash
python validate.py runs/2025-26-season/spec.yaml runs/2025-26-season/solution.yaml
```

It reports whether the solution is a valid solved schedule for that spec --
exactly the required fixtures of every division, each on a date the constraint
model accepts, with every constraint satisfied (one match per team per day,
`home_dates_used` bounds, `match_count_limits`, `fixed_fixtures`) -- exiting 0
if it complies and 1 (with a list of problems) if not. It works by building the
same CP-SAT model `solve.py` uses (`fmodel.check_schedule`), pinning each
candidate fixture/date variable to the value the solution implies and asking the
solver whether that assignment satisfies the model, so the check can't drift
from the solver's semantics. The flip side is that a fixture placed somewhere
the spec can't schedule it is named, but any other constraint breach is reported
just as "inconsistent with the spec's constraints", without a per-rule
breakdown. Two uses:

- after changing the solver/model, run it over the committed runs to confirm
  their existing `solution.yaml` files still validate -- i.e. the semantics
  didn't shift;
- after changing a constraint spec, run it with the *new* spec against an *old*
  solution to see whether that schedule would still comply. Validating against a
  spec other than the one a solution was solved from is expected here; a
  `spec_checksum` in the solution that doesn't match the given spec is reported
  as a note, not as non-compliance.

After editing a spec in a way that leaves its committed schedule standing (a
comment, say, or a change of spec format), run this to clear the resulting
checksum mismatch warnings without re-solving:

```bash
python validate.py --update-checksum runs/example/spec.yaml runs/example/solution.yaml
```

It validates as usual and then, only if the outcome is the expected one (see
`expected_invalid_reason` below), records the spec's current checksum in the
solution, leaving the rest of the file alone. The recorded `spec_checksum`
therefore identifies the spec version the solution was solved from or last
validated against. With this option the exit code is 0 if the checksum is now up
to date and 1 if the update was refused.

A solution can carry an `expected_invalid_reason` string, hand-written into its
`solution.yaml`, for a schedule that's being deliberately kept even though it
doesn't currently comply -- e.g. one kept for reference after a constraint was
tightened, or one that pins a known solver bug. `validate.py` still reports
plain non-compliance when this is set (its exit code always reflects whether
the solution actually complies), but if the two disagree -- it's marked as a
known exception yet currently validates fine, most usefully -- it prints an
extra note about that too. `report.py` shows `expected_invalid_reason`, when
set, as a banner on every page of the run's report; unlike `validate.py`, it
doesn't re-run the solver to check the annotation is still accurate -- it
trusts it, because `validation_regression_test.py` (see "Regression-testing
constraint semantics" below) already checks that in CI on every change, so a
solver or spec change that quietly resolves (or breaks) a known exception gets
caught there rather than drifting unremarked into the published site.

### Regression-testing constraint semantics

`validation_regression_test.py` (part of `python all_tests.py`, so it runs in
CI on every change) walks every `spec.yaml` + `solution.yaml` pair under
`runs/` and `validation_fixtures/`, and checks each with `validate.py` against
its own `expected_invalid_reason`. `validation_fixtures/` holds the same kind
of pair as `runs/`, but purely to pin a specific solver bug or edge case --
never published (`build_site.py` only looks under `runs/`), and often too small
or synthetic to be a real season.

This is *not* a check that every committed spec is currently satisfiable --
that would make it impossible to keep an old, deliberately non-compliant
schedule around for reference, which is exactly what `expected_invalid_reason`
is for. What it enforces is that the *recorded* expectation and the *actual*
outcome agree. A change to the solver or model that changes whether some
schedule satisfies its spec -- in either direction -- fails this test, forcing
an explicit, reviewable decision: fix a regression, or update the
`expected_invalid_reason` of the affected solution (which is itself a change a
reviewer will see in the diff).

### Spec format

A minimal spec needs `venues`, `clubs`, `teams`, `divisions` and `club_constraints`:

```yaml
name: "2025-26 Season"           # optional; shown as a subtitle on every report page

venues:
  albany-sports-hall:            # venue ID: stable, referenced from clubs (which can share one)
    name: Albany Sports Hall
    address: 1 Sports Hall Road, London N1 1AA
  hackney-community-centre:
    name: Hackney Community Centre
    address: 2 Community Lane, London E8 2BB

clubs:
  albany:                        # club ID: stable, referenced from teams/club_constraints/etc.
    name: Albany
    home_venue: albany-sports-hall
    home_start_time: "19:30"
    home_time_limit: "75+15"     # chess time control: 75 min + 15 sec/move
  hackney:
    name: Hackney
    home_venue: hackney-community-centre
    home_start_time: "19:00"
    home_time_limit: "60+15"

teams:
  albany-1:                      # team ID: stable, referenced from divisions
    club: albany
    index: 1
  hackney-1:
    club: hackney
    index: 1

divisions:                       # each team's division: the only place it's given
  1:
    scheme: double_round         # or single_round (Berger table; teams list = draw order)
    teams: [albany-1, hackney-1]

club_constraints:
  defaults:
    match_count_limits:              # spec-wide, applied to every club
      - override_key: weekly-gap     # each team plays at most once a week
        apply_per: each_team
        time_window_days: 7
        matches:
          max: 1
      - override_key: venue-capacity # at most two home matches a night
        venue_scope: home
        matches:
          max: 2
  albany:
    home_dates: [2025-09-01, 2025-09-15, 2025-09-29]
  hackney:
    home_dates: [2025-09-08, 2025-09-22]
    match_count_limits:
      - override_key: weekly-gap     # a fortnight between this club's matches
        apply_per: each_team          # (replaces the like-keyed spec-wide default)
        time_window_days: 14
        matches:
          max: 1
```

`match_count_limits` is the one match-count constraint: each entry bounds how many
matches involving a set of teams may fall in any window of `time_window_days`
consecutive days, via a `matches` mapping (`max`/`max_overrides` from above,
`min`/`min_overrides` from below) and/or a `playing_teams` one of the same shape,
which counts teams'-worth of players instead of matches. It expresses a per-team
gap (`apply_per: each_team`), a venue's concurrent-match capacity (`venue_scope:
home`, with per-date `matches.max_overrides`), a keep-these-teams-apart rule
(`teams: [...]`), and a floor on activity (`matches: {min: 1}`, e.g. at least one
match in a congress fortnight) alike. An entry can instead set `date_ranges` (a
list of `{start_date, end_date}` inclusive ranges, either end open-ended), or its
`dates` sugar (a plain list of individual dates), to bound matches within
specific calendar periods -- a school-holiday week, or the scattered dates a
club's teams can't travel -- rather than a rolling window, with `matches: {max:
0}` to bar them outright. A `venue_scope: away`/`matches: {max: 0}`/`dates`
entry is how a club (or, scoped with `teams: [...]`, one of its teams) says it
can't play away on those dates; the `venue_scope: home` form says a team can't
host; and a whole-club `matches: {max: 0}` `date_ranges` entry under `defaults`
is how a spec-wide "nobody plays these dates" block (e.g. Christmas) is
expressed. A `date_ranges` entry left open-ended on one side -- `{end_date:
...}` or `{start_date: ...}` -- with `matches: {max: 0}` is in turn how a
season start (as a `defaults` block) or a club's early end of season (a per-club
entry) is set. Every spec-wide default entry carries a unique `override_key`; a
club entry repeating one replaces that default for the club, and a club entry
with no `override_key` is additive.

That's only a fraction of what the format supports -- pinned and withheld
fixtures, season-boundary and per-club date cutoffs, and more. For the full
field-by-field reference, see:

- **[spec-schema.json](spec-schema.json)**, the JSON Schema every field is
  defined in (rendered to a browsable reference page at
  <https://amdw.github.io/fixtures/schema-docs/spec-schema.html>, published
  alongside every other run's report by the same GitHub Pages build -- see
  "Publishing via GitHub Pages" below). Adding a
  `# yaml-language-server: $schema=<path-to-spec-schema.json>` comment atop a
  spec file also gets you inline validation and autocomplete while editing it,
  in any editor using the [YAML language
  server](https://github.com/redhat-developer/yaml-language-server) (e.g. VS
  Code's `redhat.vscode-yaml` extension) -- see
  [`runs/example/spec.yaml`](runs/example/spec.yaml) for an example.
- **[`runs/example/spec.yaml`](runs/example/spec.yaml)**, a full worked
  example; its `solution.yaml` sits alongside it in
  [`runs/example/`](runs/example/), and its report is built into
  `_site/runs/example/` (locally via `build_site.py`, and on every Pages
  deploy).

New constraint types can be added to `fixturespec.py` and `fmodel.Parameters`
as they're needed; `spec-schema.json` should be kept in step with them (a
test in `spec_schema_test.py` checks the schema still accepts a
representative spec, to catch it drifting out of sync).

### Solution and report output

`solve.py` writes `solution.yaml`, listing every scheduled fixture as a
home/away team ID pair (the same IDs used under `teams` and by
`fixed_fixtures`/`exclude_fixtures` in the spec) plus its date:

```yaml
fixtures:
  - home: albany-1
    away: hackney-1
    date: 2025-09-01
```

It only makes sense alongside the spec it was solved from -- the report build
resolves each entry's team IDs against that spec's `teams` to recover each
team's division and display name.

The report build writes, for each run, into `_site/runs/<run path>/`:

- `all-matches.html` — every fixture (date, division, home, away, venue
  name, start time, time limit), followed by a list of the full venue
  name and address of every home club appearing in the table
- `division-<n>.html` — one page per division (as above, minus division),
  with its own venues list covering just that division's home clubs
- `club-<id>.html` — one page per club, headed by that club's full venue
  name and address, with a consolidated table of all the club's matches
  (followed by a count of the distinct dates the club is in action on,
  split into total / home / away) followed by one table per team
- `all-matches.csv` — one row per match, `home_team` vs `away_team`, with
  `date` (ISO `yyyy-mm-dd`), `division`, and the home club's `venue`,
  `venue_address`, `start_time` and `time_limit`
- `all-matches-by-team.csv` — two rows per match, one from each team's point
  of view (`team`, `opponent`, `home_or_away`), so a club can filter its own
  team's fixtures straight into a calendar

Each team appears as its display name, its club's name (`*_club`) and its
index within that club (`*_index`), so the club and team number are available
directly even when the display name is a `name_override`.
- `index.html` — links to all of the above (the two CSV files are linked from
  its "All matches" section)

Both CSV files cover every division, and list withheld matches (a spec's
`exclude_fixtures`) with an empty `date`, mirroring the HTML report's "TBC"
rows.

None of these files are committed: they're all build artifacts, derived from
`spec.yaml` + `solution.yaml` (the report pages and CSV) and from each other
(the index pages), and regenerated on every GitHub Pages deploy -- see
"Publishing via GitHub Pages" below.

Venue name (not the address), start time and time limit on each match are
always the *home* team's club's values. If the spec sets `name`, every HTML
page shows it in a banner above the page title. Unless the spec sets
`is_final: true`, that banner is made prominent and prefixed "NOT FINAL" (and
the page title gets a "(NOT FINAL)" suffix); set `is_final: true` once the
fixture list is finalised to drop the warning. (The CSV files carry the
fixture data only, with no such banner.)

## Development

### Testing

```bash
python all_tests.py
```

### Code Quality

```bash
# Format code with Ruff
uv run ruff format .

# Check for code issues (add --fix to auto-fix where possible)
uv run ruff check .

# Run the type checker
uv run mypy .
```

### Generating synthetic test fixtures

`genfixtures.py` generates a schedule from synthetic date rules (useful for
exercising the solver without a real spec file):

```bash
python genfixtures.py
```

### Publishing via GitHub Pages

The whole published site is assembled under `_site/` and published from the
`main` branch at <https://amdw.github.io/fixtures/> by
`.github/workflows/pages.yml`. Everything under `_site/` is a build artifact,
not source -- gitignored, and regenerated before every deploy from whatever
`runs/*/` folders (each a committed `spec.yaml` + `solution.yaml` pair) and
`spec-schema.json` are committed:

- `build_site.py` builds every run's report into `_site/runs/<run path>/` --
  the per-fixture HTML pages, the per-run and top-level index pages, *and* the
  CSV exports -- from each run folder's `spec.yaml` + `solution.yaml`. It runs
  `report.py` per run, so it needs the same dependencies (`pyyaml`, and
  `ortools` via `fmodel`); it does *not* re-run the (slow) solver.
- `build_schema_docs.py` renders `spec-schema.json` into
  `_site/schema-docs/`; it needs `json-schema-for-humans`.

Both write straight into `_site/`, so the workflow uploads that directory
as-is -- there's no separate copy/assemble step. It installs the core
dependencies plus the `docs` dependency group (`json-schema-for-humans`) --
but not the dev toolchain -- so both scripts can run.

Pull requests targeting `main` run the same `build` job but stop short of
deploying: the built site is attached to the run as a downloadable `_site`
artifact, so a reviewer can check what a PR would publish before it's merged.
Only pushes to `main` (and manual `workflow_dispatch` runs) go on to deploy.

Run the build locally any time you want a preview that exactly matches what
gets deployed:

```bash
uv run python3 build_site.py
uv run python3 build_schema_docs.py
python -m http.server --directory _site
```

Open <http://localhost:8000/>.

## License

This project is licensed under the Apache License, Version 2.0. See the
[LICENSE](LICENSE) file for details.
