# Heart Strike — agent brief

You call this spell by piping paired records to the CLI, or by linking the library. You never modify the spell.

## Call

```
heart_strike < pairs.txt     # one pair per line as a,b
```

## Input

Pairs of integers, one per line, comma-separated. A line with no comma is counted as bad and skipped.

## Output

One line: `HEART pairs=<n> equal=<e> a_wins=<x> b_wins=<y> divergence=<d> bad=<m> checksum_a=<fa> checksum_b=<fb> cleave=<c>`.

## Rules for the caller

- A zero-contribution pair means the two values were equal. A nonzero cleave means *something* parted; it does not say where — compare the columns for that.
- The `bad` count is part of the verdict. Report it; never quietly drop malformed lines from your own copy and call the streams clean.
- The checksums are FNV-1a/SplitMix64 — checksums, not signatures.
