<p align="center"><img src="assets/logo.png" alt="Heart Strike" width="280"></p>

# Heart Strike

**Status:** ✅ CAST — built and verified 2026-12-25
**Capabilities:** none — like its twin, the kernel declares no services at all.

The cleaving kernel. Blood Strike strikes one stream; Heart Strike strikes **two at once** — paired records cleaved in a single pass: both columns' checksums, where they agree, where they part, and by how much. The natural work: comparing two versions of a dataset, two feeds that should match, a ledger and its copy.

Its signature trick is the **cleave checksum**: it folds `mix(a) ^ mix(b)` per pair, so identical pairs fold a zero — *agreement literally cancels out* — and any parting rings loud. It carries the same fold/mix heart as Blood Strike (each chapter is a standalone repo, so the kernel travels with the spell) and ships as Blood functions, a C ABI library (`heart_cleave` / `heart_gap`), and a Stdio CLI.

## Receipts (2026-12-25)

- `blood check` ok · `blood lint` 0 findings · `blood test` **3/3**
- CLI: **1,000,000 pairs cleaved in 0.149s**, every field matching an independent Python implementation exactly
- ctypes: **1,000 random cleave+gap pairs** through the shared library agree
- Artifacts: 161K CLI binary, 67K shared library

## The law

Blood is early pre-alpha: no backward compatibility before 1.0, an ownership checker with known gaps, unaudited cryptography/TLS. Everything in this org is **laboratory work** — no keys, no payments, no production, no real secrets. Claims are only what the receipts show.
