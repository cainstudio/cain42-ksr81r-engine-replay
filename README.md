# KSR-84R — engine-level replay of KSR-81R

<!-- KSR81R-CORRECTION-2026-12-15:BEGIN -->
> **Correction, 15 December 2026: KSR-81R shows no second-order gain at equal compute.** Its compute-matched and larger-budget controls (P7, P8) and its compounding contrast (P13) used arms that reset their library every generation. With the library kept (KSR-143R, 40 fresh seeds, 1.001x compute), the recursive arm led by **+0.0433** (95% interval +0.0208 to +0.0659), below the study's 0.05 bar. The original files and numbers are unchanged. [Details](https://github.com/cainstudio/cain42-agi-rsi-superorganism-evidence-2026-12-14/blob/main/corrections-2026-12-15/README.md#3-ksr-81r)
<!-- KSR81R-CORRECTION-2026-12-15:END -->

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

KSR-84 recomputed KSR-81R's statistics from its raw seed files. This record goes further: it **re-executes
the published engine** (`cain-42-ksr81r-autonomous-invention/src`) for **8 of the 40 confirmatory seeds**,
all 16 arms, 10 generations, base budget 260 ops, and compares every summary field to the sealed raw files.

## Result

- **15 of 16 arms reproduce bit-for-bit** on all compared fields (solve rates, inventor-only, transfer,
  inventions, meta adoptions, false positives, eval_ops, ops/invention, compounding).
- **`SHUFFLED_FAILURE_MEMORY` is hash-seed dependent.** `diagnosis.py` picks its memory key with
  `(hash(lookup_key) + 1) % len(keys)`; Python randomises string hashing per process. On seed 1000 only
  `eval_ops_total` moves (25,637–25,893) and the science fields are invariant. **On other seeds it can also
  change solve rate and invention count**, because a different memory key exposes different failure rows.
  The full 40-seed internal clean-room run (2026-12-08) observed 6 such deviations on seeds 1001 and 1016,
  largest `final_all_solve_rate` delta 0.1333. It is a secondary null control and changes no primary
  contrast. Those deviations are disclosed in the full reproduction package.
- Verdict: **PASS for the 15 deterministic arms**, with the 16th disclosed rather than hidden.

## Scope (stated, not implied)

8/40 seeds. This is an engine replay of a subset, not a full rerun and not an independent reproduction.
External reproduction remains **PENDING**.

## Reproduce

```bash
python3 -I verify_ksr84r_offline.py .
PYTHONHASHSEED=0 python3 replay_ksr81r.py 1000 1001 1002 1003 1004 1005 1006 1007
```


## Full 40-seed independent reproduction package (2026-12-08)

The 8-seed replay is superseded as a **reproduction route** by the standalone kit:

**https://github.com/cainstudio/cain-43-independent-reproduction**

It publishes the frozen engine snapshot, all 40 sealed raw seeds, a 14-claim
specification, an independent evaluator, an 11-case adversarial suite and a
researcher-signed attestation workflow. It runs offline in 6–12 minutes on four
cores. An internal CAIN clean-room run reproduced 14/14 primary claims with 0
deterministic-arm mismatches and disclosed the 6 secondary-control deviations above.

**No unaffiliated researcher has executed it yet.** Independent live engine
reproductions remain **0**. An invitation is not a reproduction.
