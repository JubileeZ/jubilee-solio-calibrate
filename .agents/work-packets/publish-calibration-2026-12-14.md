# Active Task: Publish GW15 calibration

- **Status:** In Progress
- **Objective:** Commit and push refreshed Solio team strengths and archive snapshot.
- **Acceptance:** `data/output/team_strengths_calibrated.csv` and archive snapshot on `origin/main`; packet removed after publish.
- **Issue/Ticket:** calibrate-team-strength 2026-12-14

## Work Packet (SFDBN)

- **Status:** In Progress
- **Files:** `data/output/team_strengths_calibrated.csv`, `data/output/archive/team_strengths_calibrated_2026-12-14_22-13-40.csv`, `data/raw/team_strengths_base.csv`, `data/raw/archive/team_strengths_base_2026-12-14_22-13-38.csv`
- **Decisions:** Auto-weight from GW15 provisional-inclusive coverage; input ingested from Downloads `team_strengths.csv`.
- **Blocked:** None
- **Next:** `bash tests/verify.sh`, commit, push `origin/main`, delete packet.

## Todo
- [ ] Verify gate
- [ ] Commit calibration outputs
- [ ] Push origin/main
- [ ] Remove packet

## Blockers / Notes
- None
