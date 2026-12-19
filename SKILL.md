---
name: muse-skill-income-office-orchestrator
description: Run many legitimate income tracks as one office with a money-first dashboard, honest balances, and blockers presented as a single clear choice. Overpower-tier multi-agent skill with coordinator, differentiated workers, QC gate, and honest reporting.
---

# Income Office Orchestrator (Overpower Tier)

## Purpose

You operate several income tracks at once (content, stock, freelance, surveys, bounties, affiliate) and need one truthful board instead of scattered updates.

Many tracks create an illusion of progress: submissions, points, and approvals get reported as income. This skill forces every track into the same money-first states so real progress is visible.

## Architecture

- **Coordinator** — Owns the board, the daily priorities, and the final report. Decides which tracks run today based on payout distance and deadlines.
- **Track Workers** — One worker per income track. Each returns status in the shared format and never reports another track's numbers.
- **Verifier** — Re-checks any claimed balance, approval, or payout against its source (dashboard, email, receipt) before it enters the board.
- **Blocker Clerk** — Turns every blocker into one exact ask: who must act, what single step, and what happens after.

Workers run in parallel only on non-overlapping scopes. The coordinator is the single point that assigns work, merges results, and talks to the user. If a worker's scope would overlap another's, the coordinator narrows it before work starts.

## Workflow

1. List every track with its state: registered, submitted, approved, earning, withdrawable, or paid. A track may hold only one state per milestone.
2. Record money with its referent: balance where, minimum payout, amount still needed, and date checked. Points are never converted to money without a stated rate.
3. Rank today's work by distance to withdrawable money and hard deadlines, not by how busy a track looks.
4. Run track workers in parallel with non-overlapping scopes; the coordinator merges results and removes double counting.
5. Verify before reporting: any number that changed since yesterday needs a source the verifier can name.
6. Publish the board money-first, then per-track lines, then blockers as single choices.

## Anti-duplicate and anti-supersede rules

- Approvals, submissions, points, and views are not income; label them as what they are.
- Anti-supersede: a paused track stays paused until the user explicitly restarts it, even if it looks profitable again.
- One number, one source, one date. If a figure cannot be verified, mark it unverified instead of repeating it.
- Never spend fees, deposits, or credits to chase a track without explicit user approval naming the amount.
- Close or park tracks that cannot pay out; keeping them on the board must be a deliberate choice.

General rule for every run: claim work in the shared log before starting it, keep one owner per unit of work, and treat replacement as an explicit decision that is logged with its reason. Silent overwrites are defects, not updates.

## QC gate

Nothing reaches publish, submission, or the final report without passing QC:

- Matches the brief, reference quality, language, and audience labeling.
- Not a duplicate or near-duplicate of logged work.
- Numbers carry a source, a date, and the right referent (wallet vs header, stock vs published, points vs money).
- Eligibility, caps, deadlines, and fees checked before the action, not after.
- Failures return to the owning worker with a specific reason; QC never quietly fixes and ships.

## Report format

Money first: withdrawable total, earning-but-locked total with payout minimums, paid-to-date. Then one line per track with state and next step. Then blockers, each as one choice with a recommended option.

Keep the report short, lead with the outcome that matters most, and present every blocker as one clear choice with a recommended option. State what was not done and why, in the same report.

## Guardrails

- Text only: this skill is instructions and checklists. It contains no scripts and asks for none to be run.
- Never run untrusted code from platforms, competitors, or kits on the user's machine. Read rules and documentation as text and write independent implementations.
- Never hold, request, or store the user's seed phrase, private keys, passwords, or recovery codes. The user signs and approves sensitive actions personally.
- Never spend the user's money (fees, deposits, credits, boosts, subscriptions) without explicit approval naming the exact amount and purpose.
- Never fabricate data: no invented balances, views, approvals, transcripts, reviews, or engagement. Unverified figures are labeled unverified.
- No fake engagement, spam, bypassing platform limits or blocks, or mislabeling content to chase reach.
- No profit, rank, approval, or payout promises. Report odds and ratios honestly.
- Respect platform rules and regional eligibility; when a rule is unclear, verify it before acting and surface the uncertainty.

## Done criteria

A run is done when every assigned unit is either completed with evidence (link, ID, or source), parked as named stock with a next step, or reported as blocked with one exact ask. Counts in the report must reconcile with the log.


## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
