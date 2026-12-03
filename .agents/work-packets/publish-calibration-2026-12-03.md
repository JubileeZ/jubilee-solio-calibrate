# Active Task: Publish calibration refresh

- **Status:** In Progress
- **Objective:** Commit and push refreshed Solio team strengths and archive snapshot.
- **Acceptance:** Verify CSV schema, run delivery gate, commit and push calibration outputs and archives.
- **Issue/Ticket:** None

## Work Packet (SFDBN)

- **Status:** In Progress
- **Files:** `data/raw/team_strengths_base.csv`, raw archive, calibrated output, output archive
- **Decisions:** FPL refresh was unavailable; CLI produced documented 0% FPL / 100% base fallback.
- **Blocked:** Live FPL data unavailable due DNS/network resolution failure.
- **Next:** Verify outputs and delivery gate, then publish if checks pass.

## Todo
- [ ] Verify CSV files and schema
- [ ] Run `bash tests/verify.sh`
- [ ] Commit and push verified files

## Blockers / Notes
- Live empirical data was unavailable; no gameweeks or provisional matches were included.
