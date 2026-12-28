# Heart Strike — the spell

**Status:** Cast

## Purpose

The cleaving kernel. Blood Strike strikes one stream; Heart Strike strikes **two at once** — paired records cleaved in a single pass: both columns' checksums, where they agree, where they part, and by how much. The natural work: comparing two versions of a dataset, two feeds that should match, a ledger and its copy.

Its signature trick is the **cleave checksum**: it folds `mix(a) ^ mix(b)` per pair, so identical pairs fold a zero — *agreement literally cancels out* — and any parting rings loud. It carries the same fold/mix heart as Blood Strike (each chapter is a standalone repo, so the kernel travels with the spell).

## The three surfaces

1. **Blood functions** (`cleave_pair` / `gap64`) for other spells to call.
2. **A C ABI library** (`heart_cleave` / `heart_gap` in `libheart_strike.so`) for any language.
3. **A Stdio CLI** over paired records.

## Protocol (CLI)

Standard input carries one pair per line as `a,b`. A line with no comma is counted as `bad` and never struck. The output is one line:

```
HEART pairs=<n> equal=<e> a_wins=<x> b_wins=<y> divergence=<d> bad=<m> checksum_a=<fa> checksum_b=<fb> cleave=<c>
```

`divergence` sums the per-pair gaps |a−b|. `checksum_a` and `checksum_b` fold each column; `cleave` folds mix(a) ^ mix(b) per pair, so a stream of identical pairs cleaves toward zero-contribution pairs.

## Limits

The declared operating limit is 1,048,576 input bytes and 1,000 ms of execution. The host enforces the limits. At the cast, 1,000,000 pairs cleaved in 0.149s.

## Failure modes

- Malformed lines are counted, never struck — a bad line cannot poison the checksums, and it cannot hide either: it stands in the `bad` count.
- The checksums are FNV-1a folds and SplitMix64 mixes — checksums, not cryptographic hashes (see SECURITY.md).
