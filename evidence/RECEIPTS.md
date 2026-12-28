# Evidence — Heart Strike

Original receipts recorded 2026-12-25 at the cast; retrofit receipts re-run fresh 2026-12-27 (Milestone 3). Toolchain: blood 0.0.23 (#304e45c1, store vintage #ce5d0f30).

- `blood check` — pass.
- `blood lint` — 0 findings.
- `blood test` — 3 of 3 pass (agreement cancels, parting rings; one pass cleaves both columns; malformed lines counted, never struck).
- Artifacts: CLI binary `heart_strike`, 164,864 bytes; shared library `libheart_strike.so`, 68,848 bytes.
- Fixture: `fixtures/pairs.txt` (5,5 / −3,10 / 7,2) → `HEART pairs=3 equal=1 a_wins=1 b_wins=1 divergence=18 bad=0 checksum_a=5906501593140827200 checksum_b=12546928610778550932 cleave=12431072908907739727`.
- Independent implementation: at the cast, an independent Python implementation matched every CLI field exactly over 1,000,000 pairs (0.149s), and 1,000 random cleave+gap pairs through the shared library agreed.
- Independent review: pending. The spell stands at Cast, not Verified.
