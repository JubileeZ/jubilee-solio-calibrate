---
name: calibrate-team-strength
description: Calibrate Solio team attack and defense strengths against empirical FPL match performance, calculate this season's Home Advantage Factor, and commit/push outputs by default. Use when calibrating team strengths, updating Solio CSV exports, or extracting the empirical home/away percentage for Solio web planner.
---

# Calibrate Team Strength

Calibrate Solio team attack and defense strengths (`Goals`, `Goals Conceded`) using official Fantasy Premier League fixture data, underlying chances ($xG, xGC$), and leave-one-out schedule difficulty normalization. Calculates this season's empirical league-wide Home Advantage Factor ($h$).

## When to use

- Calibrating Solio team strength CSV exports with real-time FPL match data
- Extracting the empirical Home Advantage Factor % for entry into the Solio web planner
- Applying venue-neutral strength ratings to avoid double-counting home advantage
- Running automatic seasonal progression weighting based on completed gameweeks

## Execution

Run from `/home/jubileez/jubilee-solio-calibrate` regardless of caller's working directory. Before calibration or Git writes, verify `git rev-parse --show-toplevel` returns that path and `git remote get-url --push origin` identifies `JubileeZ/jubilee-solio-calibrate` on GitHub. Publish from local `main` to that repository's `origin/main` only. If repository identity or branch differs, resolve it before writing or publishing.

Run the calibration engine CLI with `--force-refresh` by default to fetch live FPL fixture data and include all provisionally finished matches:

```bash
uv run solio-calibrate \
  --input "/path/to/team_strengths.csv" \
  --auto-weight \
  --force-refresh \
  --json
```

Or with manual fixed weight:

```bash
uv run solio-calibrate \
  --input "/path/to/team_strengths.csv" \
  --weight 0.50 \
  --force-refresh \
  --json
```

### CLI Parameters

| Flag | Default | Description |
|------|---------|-------------|
| `-i, --input` | `data/raw/team_strengths_base.csv` | Path to original Solio team strength CSV export (automatically archived to `data/raw/archive/` and promoted to active base strength if a new file is supplied) |
| `-o, --output` | `data/output/team_strengths_calibrated.csv` | Destination path for calibrated CSV; defaults to canonical latest output while archiving each run to `data/output/archive/team_strengths_calibrated_YYYY-MM-DD_HH-MM-SS.csv` |
| `--no-ingest` | `false` | Do not promote or archive new input into `data/raw/team_strengths_base.csv` |
| `--ingest-raw` | `false` | Force promoting and archiving input into `data/raw/` even if `--output` is specified |
| `-w, --weight` | `0.50` | Blend weight [0.0–1.0] for FPL empirical form vs Solio base |
| `--auto-weight` | `false` | Dynamically scale weight based on completed gameweeks (0.0 if unplayed) |
| `--max-gameweek` | `None` | Upper bound gameweek to include |
| `--json` | `false` | Emit machine-readable JSON summary payload to stdout |
| `--force-refresh` | `false` | Force fresh download from FPL API ignoring local cache (always set `true` in agent skill runs to capture provisional matches) |
| `--offline` | `false` | Use local cache without network requests |

## Delivery & Commit-Push Workflow

Default for this user: calibration request authorizes commit and push to `JubileeZ/jubilee-solio-calibrate` `origin/main`. After verification passes, publish automatically without asking again. Honor explicit local-only requests and active approval, policy, or tool blocks.

1. **Verify CSV Output**: Confirm `data/output/team_strengths_calibrated.csv` and the archive snapshot in `data/output/archive/` exist, conform to the 3-decimal schema, and have valid values.
2. **Create Publish Work Packet**: Create `.agents/work-packets/publish-calibration-YYYY-MM-DD.md` (using current date) from `.agents/work-packet.md.tmpl`:
   - Objective: `Commit and push refreshed Solio team strengths and archive snapshot.`
   - Files: `data/output/team_strengths_calibrated.csv`, `data/output/archive/...` (and `data/raw/...` if ingested).
3. **Verify Gate**: Run `bash tests/verify.sh` to ensure all tests and schema checks pass.
4. **Stage and Commit Data**:
   ```bash
   git add data/output/team_strengths_calibrated.csv data/output/archive/team_strengths_calibrated_*.csv data/raw/team_strengths_base.csv data/raw/archive/team_strengths_base_*.csv .agents/work-packets/publish-calibration-*.md
   git commit -m "data: refresh GW<X> team strength calibration"
   ```
5. **Push Remote**: Push commits to upstream branch:
   ```bash
   git push origin main
   ```
6. **Close & Delete Work Packet**: Remove the temporary work packet file, commit its removal to keep the repo clean, and push:
   ```bash
   git rm .agents/work-packets/publish-calibration-YYYY-MM-DD.md
   git commit -m "chore: close calibration refresh packet"
   git push origin main
   ```
7. **Verify remote**: Check `git ls-remote --exit-code origin refs/heads/main` matches local `HEAD` before reporting publication complete.

### Publication blocked

Finish local CSV and gate verification even if publication is blocked. Preserve verified outputs and any local commit. After verification passes, lead the final report with **Verified locally — push pending**. State blocking step and exact reason, last confirmed remote state, and local commit hash if available. Ask the user to approve or unblock the push, or to run it manually if agent publication is unavailable. Name destination `JubileeZ/jubilee-solio-calibrate` `origin/main` and specify remaining steps. If verification fails, report the failing check and hold publication.

## Agent Reporting Protocol

When invoking this skill, parse the output and report directly in the response:

1. **Calibrated CSV Location**: Provide clickable file links to the generated output CSV and its archive snapshot.
2. **Gameweek Coverage**: State the numerical gameweek coverage prominently:
   - When provisional matches exist: `**Gameweek Coverage**: GW1–GW<X> (plus <N> provisional matches in GW<Y>)`
   - When no provisional matches exist: `**Gameweek Coverage**: GW1–GW<X> (fully completed)`
3. **Provisional Matches Status**: Explicitly declare provisional match status in all runs:
   - If included: list each provisional fixture and scoreline (e.g. `ARS 2–1 LEE`), confirming live stats were factored into empirical ratings.
   - If none: explicitly state `None (0 provisional matches — all fixtures finalized)`.
4. **Home Advantage Factor**: Clearly state the single empirical Home Advantage Factor % (e.g. `8.32%`) and instruct the user to configure this parameter in the Solio web planner. Do not state or compare against a Solio default value because it can change.
5. **Solio Web Planner Configuration Reminder**: Remind user to configure variance-control rules in external Solio planner. Keep reminder concise and link [`docs/research/solio-solver-rules-variance-constraints.md`](docs/research/solio-solver-rules-variance-constraints.md); full recommended settings must appear in final report section by default. Do not ask user to request/show rules.
6. **Venue Neutrality Confirmation**: Note that the generated table values are venue-neutral, allowing Solio's planner to apply the home factor on top without double-counting.
7. **Summary Table**: Display a Markdown comparison of original vs calibrated Goals and Goals Conceded for all 20 teams, indicating matches played, the exact blend weight used (`Weight (FPL / Base)`, e.g. `37% / 63%` or `0% / 100% (Base fallback)` if unplayed) to make clear which team is using what weight when gameweeks are partially played, and data coverage.
8. **CSV Schema Verification**: Confirm that the output CSV retains the clean Solio format (`Team,Goals,Goals Conceded`) quantized to 3 decimal places without extra metadata.
9. **Git Publication Status**: Report observed status and calibration commit hash. For blocked publication, use the opening notice and action request above.
10. **Recommended Solio Planner Rules**: Append full current Section 6 from [`docs/research/solio-solver-rules-variance-constraints.md`](docs/research/solio-solver-rules-variance-constraints.md) after Git Publication Status. Render all five rule groups, attacking/cross-play guidance, and Solio approximation caveats inline; keep linked guide as sole source for values. Do not substitute a link, click, or "show rules" prompt for the full section.

### Report Template

Use this Markdown layout for the user-facing report:

````markdown
### Calibration Complete

The calibrated team strengths have been computed and exported using official FPL match data.

#### 1. Calibrated Output File
- **Calibrated CSV:** [`data/output/team_strengths_calibrated.csv`](data/output/team_strengths_calibrated.csv)
- **Archived Snapshot:** [`data/output/archive/team_strengths_calibrated_<TIMESTAMP>.csv`](data/output/archive/team_strengths_calibrated_<TIMESTAMP>.csv)

#### 2. Gameweek Coverage
- **Gameweek Coverage:** **GW1–GW<X> (plus <N> provisional matches in GW<Y>)**
- **Blend Weight:** **<WEIGHT>**

#### 3. Provisional Matches Status
- **Provisional Matches:**
  - `<HOME> <H_SCORE>–<A_SCORE> <AWAY>`
  *(or `None (0 provisional matches — all fixtures finalized)`)*

#### 4. Home Advantage Factor
- **Empirical Home Advantage Factor ($h$):** **`<FACTOR>%`**
- Configure this value in the Solio web planner setting.

#### 5. Solio Web Planner Configuration Reminder
- **Solio Web Planner Rules**: Configure variance-control rules before optimizing. Full recommendations appear at the end of this report; see [`docs/research/solio-solver-rules-variance-constraints.md`](docs/research/solio-solver-rules-variance-constraints.md) for rationale.

#### 6. Venue Neutrality Confirmation
The calibrated `Goals` and `Goals Conceded` ratings are venue-neutral, allowing Solio's planner to apply the home factor on top without double-counting.

#### 7. Complete 20-Team Calibration Summary

| Team | Matches Played | Weight (FPL / Base) | Original Goals | Calibrated Goals | Original Conceded | Calibrated Conceded | Data Coverage |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| **ARS** | 6 | 37% / 63% | 1.959 | **1.866** | 0.890 | **0.804** | GW1–GW6 |
| **AVL** | 7 | 37% / 63% | 1.410 | **1.329** | 1.558 | **1.547** | GW1–GW7 (Provisional) |
| ... | ... | ... | ... | ... | ... | ... | ... |

#### 8. CSV Schema Verification
The exported CSV conforms strictly to Solio's standard schema (`Team,Goals,Goals Conceded`) quantized to 3 decimal places without extra metadata.

#### 9. Git Publication Status
- **Commit:** `<COMMIT_HASH>` (`data: refresh GW<X> team strength calibration`)
- **Remote:** `JubileeZ/jubilee-solio-calibrate` `origin/main` — <observed publication status>

#### 10. Recommended Solio Planner Rules (F3-Aligned Approximation)

<Render full current Section 6 from [`docs/research/solio-solver-rules-variance-constraints.md`](docs/research/solio-solver-rules-variance-constraints.md) inline here, including values, attacking/cross-play guidance, and approximation caveats.>
````
