# Active Task: Publish calibration 2026-11-30

- **Status:** In Progress
- **Objective:** Commit and push refreshed Solio team strengths and archive snapshot.
- **Acceptance:** Calibrated CSV and archive verified, delivery gate passes, changes pushed to origin/main, packet removed.
- **Issue/Ticket:** Calibration skill run

## Work Packet (SFDBN)

- **Status:** In Progress
- **Files:** `data/raw/team_strengths_base.csv`, `data/raw/archive/`, `data/output/team_strengths_calibrated.csv`, `data/output/archive/`, this packet
- **Decisions:** Use supplied Solio export with automatic seasonal weighting and fresh official FPL data through GW12.
- **Blocked:** None
- **Next:** Run the delivery gate, commit and push, then close the packet.

## Todo
- [x] Run calibration and verify CSV outputs
- [ ] Run `bash tests/verify.sh`
- [ ] Commit, push, and remove this packet

## Blockers / Notes
- None
