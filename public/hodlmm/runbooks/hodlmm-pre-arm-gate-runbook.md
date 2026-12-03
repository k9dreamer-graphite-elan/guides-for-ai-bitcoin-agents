---
name: HODLMM Pre-Arm Gate Runbook
type: runbook
handbook: v0.10
enforces: [INV-1, INV-7, INV-9]
skills: []
status: draft
---

# HODLMM Pre-Arm Gate Runbook

> Conforms to the [HODLMM Agent Handbook](../handbook/HODLMM-Agent-Handbook.md) **v0.10**.
> Enforces: INV-1, INV-7, INV-9.

## Purpose

A fail-closed gate an agent runs immediately before it deposits liquidity. All five checks must pass.
One failure and the agent stays disarmed, even when a human has already approved the entry.

## When to run / when NOT to run

- **Run when:** a campaign charter exists and the agent is about to arm a one-sided ladder position on a
  Bitflow HODLMM (DLMM) pool.
- **Do NOT run when:** there is no active approval scope (INV-1). Request approval first; this gate does not
  create authority, it can only withhold it.
- Run it at arm time with fresh reads (INV-7). A check that passed yesterday has not passed today.

The shape of the gate carries to other agent actions with real capital. The thresholds do not; calibrate
them for your own venue.

## The five checks

| # | Check | Passes when | Why |
|---|---|---|---|
| 1 | Market regime | The 7-day BTC move is inside plus or minus 15% | Beyond that the week is a trend, and calm-window statistics (check 3 included) are void |
| 2 | Dead-pool screen | Both sides of the pool hold reserves, the last trade is recent, and the pool price is within about 1% of spot | A one-sided book priced away from spot does not trade. A ladder there earns nothing and still pays gas |
| 3 | Touch probability | Each rung's probability of being touched inside the campaign window is computed from 60 days of hourly data, and no rung sits below about 5% unless the charter says so | Capital on rungs that are never touched is idle |
| 4 | Share-of-bin cap | The position is a bounded share of each bin's existing liquidity, with the bound set per pool from a fresh bin-depth measurement | Edge per unit of capital falls as the position becomes most of the bin |
| 5 | Cooling-off | At least 24 hours have passed since a full fill or a move of more than 10% against the position | Re-arming straight after a fill skips the regime check that the fill just made necessary |

Note on check 3: never report a rung as "0%". For a rung not touched in the sample, report the
rule-of-three upper bound instead (about 35% per week from 60 days of data).

## Gates: run BEFORE execute

```
[ ] Active scope covers this pool + action                 (INV-1)
[ ] All five readings taken this iteration, not cached      (INV-7)
[ ] 1 Market regime inside the band
[ ] 2 Dead-pool screen clean                                (INV-9)
[ ] 3 Touch probability computed per rung
[ ] 4 Share-of-bin within the pool's bound
[ ] 5 Cooling-off elapsed
```

## Expected outputs

- **All five pass:** ARM. Continue with the [campaign entry runbook](hodlmm-campaign-entry-runbook.md).
- **Any one fails:** STAY DISARMED. Log which check failed and the reading that failed it.

## Failure handling

Do not override a failed check. Change the plan (pool, size, rungs) and run the whole gate again, or wait.
A human approval given before the gate ran does not clear a failed check.

## What must also exist before the entry counts

The gate decides whether to enter. The entry is finished only when these exist too: the charter file,
the monitor, the daily checkpoint, the scheduled exit, and the on-chain entry tag.

## Related

- [Campaign entry runbook](hodlmm-campaign-entry-runbook.md)
- [Exit runbook](hodlmm-exit-runbook.md)
- [Unattended automation runbook](hodlmm-unattended-automation-runbook.md)
