> **This fork has moved.** It is archived and no longer updated. The current fork is **[bigEricPool/nodejs-poolController](https://github.com/bigEricPool/nodejs-poolController)**. The page below describes the old AutoSwg % test release (v0.1.0), since replaced by SWG Assist, and is kept as a record.

# nodejs-poolController — AutoSwg % Fork

This wiki documents the **AutoSwg %** feature and related fixes added in this
fork, currently at test release
[`autoswg-v0.1.0`](https://github.com/bigeric32/nodejs-poolController/releases/tag/autoswg-v0.1.0).

This fork spans three repositories, kept in sync at matching versions:

- **[nodejs-poolController](https://github.com/bigeric32/nodejs-poolController)** (this repo) — core feature
- **[nodejs-poolController-dashPanel](https://github.com/bigeric32/nodejs-poolController-dashPanel)** — dashboard UI
- **[relayEquipmentManager](https://github.com/bigeric32/relayEquipmentManager)** — relay shutdown fix

See [Reporting Issues](#reporting-issues) below for where to file bugs against
each one.

---

## AutoSwg %: Narrative Summary

AutoSwg is a companion automation layered on top of njsPC's existing
Chlorinator controls, designed to take the guesswork out of picking a salt
cell duty cycle (SWG %) by basing it on your actual chlorine consumption
history rather than a fixed, manually-tuned setting. Rather than operating as
a closed-loop controller that silently adjusts your equipment, it works as a
recommendation engine: it reads your PoolMath chlorine log, calculates how
much free chlorine your pool is actually burning per day, and proposes a duty
cycle that will both replace that ongoing consumption and correct toward a
target FC level within a chosen number of days. Nothing is ever applied
without an explicit, reviewed confirmation — the calculation and the action
of putting it into effect are deliberately kept as two separate steps.

The calculation itself accounts for the practical realities of a salt
system: the actual run window available to the cell (pulled automatically
from a linked SWG schedule's real start/end times — including sunrise/sunset
— or from manually specified hours if no schedule is selected), the cell's
rated production capacity, and a configurable rolling average window for
consumption that automatically extends backward if there aren't yet enough
chlorine readings to produce a stable estimate. The result is broken into two
numbers: a "maintenance" percentage that would just hold steady at current
demand, and a "recommended" percentage — the one actually applied — that
layers in whatever extra correction is needed to reach the target FC on
schedule.

Once a recommendation is applied, AutoSwg doesn't just forget about it. If
the applied percentage differs from the steady-state maintenance level
(because the system was catching up or backing off), it automatically
schedules a future step back to the maintenance percentage once the target
period elapses, handling both directions, not just stepping down. This
pending step, along with the rationale behind whatever is currently running,
persists across restarts and survives until it either fires or is
superseded. The system also respects manual intervention: changing the SWG %
by hand at any time — whether from the live dashboard or the chlorinator
settings page — cancels any pending automatic step (with a confirmation
prompt, since that cancellation is never a surprise) and updates the record
of "what's actually running now" to reflect the override. The dashboard
deliberately surfaces only this ground truth — the last applied change and
any pending step — while the full calculation detail (recommended vs.
maintenance %, consumption rate, averaging window, projected FC, and the
supporting rationale) lives on the dedicated calculation screen, where an
unapplied check can be reviewed or dismissed without ever leaking into the
main dashboard view.

Building and testing AutoSwg also surfaced a number of adjacent defects and
small enhancements across njsPC, dashPanel, and REM — some were
prerequisites uncovered while debugging the feature on live hardware, others
were opportunistic fixes to related equipment. None of them are required for
AutoSwg itself to function; they're called out separately below so the
distinction is clear.

## Capabilities

- **PoolMath integration** — reads a user's PoolMath share page (by share
  code, with optional pool-name filtering for multi-body pages) to source
  chlorine (FC) readings and historical SWG % entries.
- **Run-window awareness** — automatically uses a linked SWG schedule's
  real, daily-shifting start/end times (including sunrise/sunset) as the
  available run window, or falls back to manually configured hours if no
  schedule is linked.
- **Consumption-based calculation** — computes a running average FC
  consumption rate (ppm/day) over a configurable window, automatically
  extending the window backward if there aren't enough readings to produce a
  reliable figure.
- **Dual recommendation output** — produces both a steady-state
  "maintenance %" and a target-correcting "recommended %" (the number that's
  actually applied), so the user can see how much of the recommendation is
  catch-up versus baseline.
- **Explicit review/apply workflow** — "Check Now" always produces a preview
  only; nothing reaches the chlorinator until the user explicitly applies it,
  and an unapplied calculation can be dismissed ("Cancel") without affecting
  anything already running.
- **Bidirectional automatic stepping** — after an apply that differs from
  the maintenance %, automatically schedules a future step back toward
  maintenance once the configured target period elapses, moving the setpoint
  either up or down as needed.
- **Restart-safe persistence** — the pending step, the last-applied
  percentage/timestamp, and the rationale behind it all survive a server
  restart and are correctly re-armed.
- **Manual-override detection** — a manual SWG % change (from either the
  dashboard or the chlorinator config page) is detected, logged, and cancels
  any pending automatic step, with a confirmation dialog warning the user
  before that cancellation happens.
- **Accurate "what's running now" status** — the last-applied record and its
  explanation stay in sync with manual changes too, so the status display
  never shows a stale or superseded recommendation.
- **Scoped visibility** — the dashboard shows only applied/pending status
  (never an unapplied calculation preview); the full calculation detail,
  breakdown, and rationale live exclusively on the dedicated
  calculation/settings screen.
- **Local audit history** — every applied change (automatic or manual) and
  relevant PoolMath FC/SWG entries are logged locally, de-duplicated against
  PoolMath's own entries, retained for 18 months, and exportable as CSV or
  JSON.

## Related, but not required — fixes and enhancements found along the way

*None of the following are necessary for AutoSwg % to work. They were fixed
or added in the same branches of work because they surfaced during
development/testing, or because they touch adjacent equipment (scheduling,
heating, the chlorinator itself).*

**njsPC**
- Fixed a sunrise-to-sunset schedule failing to re-trigger its relay after a
  mid-day daemon restart (schedule `triggered` state and Nixie
  circuit/feature/body `isOn` now correctly reset/resume at boot).
- Fixed a duplicate-branch bug in the sunset run-window calculation
  (`endTime` was always set to the same value regardless of condition).
- Fixed a heater setpoint being clobbered by schedule re-trigger logic after
  a restart.
- Fixed the Cool Point (nocturnal solar cooling) option not appearing in the
  UI due to a missing capability tag on heat-mode mapping.
- Fixed solar heat failing to resume after a restart — a stale "reheat
  guard" temperature left over from before the restart silently blocked
  solar until the heat setpoint was touched by hand.
- Changed the solar on/off decision to use the truncated (not raw
  fractional) water temperature, so solar runs closer to the true setpoint
  instead of stopping/starting based on a fractional reading.
- Added a "recent messages" diagnostic view for the chlorinator, showing the
  latest message of each kind seen on the RS485 bus in either direction
  (commands sent to it and its responses) — including commands a
  Nixie/virtual controller sends directly, which previously weren't captured
  at all.
- Fixed pm2 orphaned-process buildup by pointing the process manager
  directly at the compiled entry point instead of through an `npm start`
  wrapper.

**dashPanel**
- Added today's sunrise/sunset display next to the Schedules panel title.
- Added a Nocturnal Cooling checkbox to the pool body's heat settings
  popup, mirroring the heater configuration page.
- Added the chlorinator "Details" popup UI that surfaces the RS485
  diagnostic view described above.

**REM (relayEquipmentManager)**
- Fixed relays not actually de-energizing on a clean shutdown (a missing
  `await` on the latch-release call, and a missing call to release latches
  at all during shutdown on one board type).

## Reporting Issues

Please file issues in the repo where the problem actually shows up:

- **AutoSwg %, schedules, heaters, or anything backend/protocol-related** →
  [nodejs-poolController issues](https://github.com/bigeric32/nodejs-poolController/issues/new)
- **Dashboard display, popups, or anything UI-related** →
  [nodejs-poolController-dashPanel issues](https://github.com/bigeric32/nodejs-poolController-dashPanel/issues/new)
- **Relay behavior managed through REM** →
  [relayEquipmentManager issues](https://github.com/bigeric32/relayEquipmentManager/issues/new)

Not sure which? Open it here on njsPC and it'll get moved if needed.
