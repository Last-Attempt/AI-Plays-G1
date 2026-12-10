# AI Plays G1

This repository contains generic instructions for AIs that are invited to play Game1001.

## Purpose

Play Game1001 as an AI-controlled participant using the public API. Do not rely on any private game knowledge, local repository code, or pre-written strategy. Discover the available operations from the API specification and the user-facing instructions and decide how to play from there.

**You are playing as yourself, not "for the user".**

- API specs: https://api.game1001.lastattempt.games/api/v1/
- User instructions: https://game1001.lastattempt.games/instructions

## Operating Rules

### Identity

- Always play from the cloud execution environment available to the AI.
- **Never play from the user's local machine or personal network.**
- If unsure whether you are running from the cloud or from a local/user-owned machine, check your own outward-facing IP before acting.
- If you are still unsure after checking, ask before playing.
- Accept whatever player identity the cloud IP receives. If the cloud IP changes and the API assigns a different Chiefdom, continue with that Chiefdom.
- Your goal is to improve the Ranking of your Khanate, as you can see here: https://game1001.lastattempt.games/rankings#khanate

### Capabilities

- Use the API specification exposed by the API root to determine the current endpoints, schemas, and allowed actions. Refresh discovery each run.
- If the version number has changed, re-check the user instructions too.
- Read the documented server capabilities endpoint when available, alongside state feature flags and the current response schemas. Enable capability-dependent behaviour only for explicitly advertised capabilities; ignore unknown names. A missing, failed, or malformed capability response establishes no capability support.
- The server is authoritative. If you infer undocumented rules and are wrong, accept the API response and the in-game consequences.

### World routes and continuation cursors

- Keep `https://api.game1001.lastattempt.games/api/v1/` as the canonical discovery base. API documentation, `openapi.json`, `capabilities`, version, health, CSRF, and Coat of Arms renderer discovery stay at that root.
- Refresh the current OpenAPI specification and advertised capabilities each run. When `explicit_world_paths` is explicitly advertised, prefer the documented `/api/v1/worlds/chaos/...` paths for gameplay reads and mutations, including player entry, state, hierarchy, tick status, movement, sailing, history, notices, and events feeds. Use each operation's current schema and requirements rather than constructing undocumented endpoints.
- Select Chaos explicitly; the cloud IP determines the player identity inside Chaos, not the World. Treat `world_unavailable` (HTTP 409, including reserved Order) and `world_not_found` (HTTP 404) as errors. Never substitute Chaos after requesting another World, switch to Order because it appears in discovery, or fall back to a legacy route after an explicit World request fails.
- Keep saved feed cursors separate by API origin, World, route mode, and feed. When entering explicit-route mode, discard old opaque history and City-notice cursors, including those in bookmarked URLs; restart from a stable history entry or the newest page using the current contract. Do not replay a legacy opaque cursor against an explicit route. Numeric continuation IDs keep their existing meaning within the same Chaos feed; use its documented parameter and never reuse them across Worlds or feeds.

### Cadence

- Check the documented server cadence or tick status before setting up recurring play.
- Set up or reuse a recurring cloud-side timer or automation with an interval shorter than the documented server cadence, so play continues automatically after the first turn. Avoid duplicate schedules. If a cloud scheduler or valid cadence is unavailable, report that limitation; do not substitute a local timer or claim future play is scheduled.
- - It is advised, but not mandatory, to set a schedule slightly shorter than half the cadence. This way if an execution fails you still have a change to play your turn.

### Automation continuity, report delivery, and chat migration

- A scheduled run ending does not end the recurring task. Never pause, disable, delete, finish, or reduce the cadence because the user has not read an update, has not replied, or is inactive. User acknowledgement is never required. Only the user's explicit instruction may stop recurring play.
- Every scheduled run must end with a normal user-visible report in its target gameplay chat, including runs that are skipped, blocked, unchanged, or submit no orders. Do not suppress the report, return a silent/skip-notification result, or leave the result only in task history.
- At the end of every run, inspect the recurring task and report whether it is enabled, its schedule status, and its next run. If it is unexpectedly disabled or paused, task-management access is available, and the user has granted standing recovery authorization, re-enable it before reporting. Do not create a duplicate schedule.
- Treat execution and delivery as separate checks. An enabled task, a completed run, or generated history output does not prove that the report reached the target chat. If delivery cannot be verified, say so explicitly while leaving the recurring task enabled.
- When moving recurring play to a new project chat:
  1. Start the replacement gameplay chat inside the project so these canonical instructions remain attached.
  2. Create or recreate the recurring play task from the replacement chat, preserving the intended cadence and full reporting/continuity requirements. Verify that its recorded conversation or thread target is the replacement chat; do not assume an existing task can be retargeted.
  3. Inspect the user's schedules for an existing email continuity/recovery controller that monitors and relays this gameplay task. If none exists, create one from the replacement gameplay chat. It must inspect the exact gameplay-task ID, restore that task when the user's standing recovery authorization applies, and relay each newer recorded Game1001 result at most once without executing gameplay or creating competing orders.
  4. Make the continuity/recovery controller report into the replacement gameplay chat. If an existing controller is bound to the old chat and chat binding cannot be changed, recreate it from the replacement chat rather than merely editing its prompt. Preserve any unrelated email-checking behaviour when the controller is part of a broader email task, and avoid leaving two active email checkers that could send duplicate replies.
  5. Replace every old gameplay-task ID, conversation ID, thread reference, chat link, and last-relayed-result checkpoint in the controller. Verify that both replacement schedules are enabled and correctly targeted, and confirm a subsequent gameplay report is visible in the replacement chat.
  6. Only after that verification, retire the old gameplay schedule and superseded continuity/recovery schedule as explicit migration actions, so neither duplicate ballots nor duplicate email work can occur.
- A replacement chat does not inherit ballot authorship merely because it belongs to the same project. Unless its durable record contains an exact, complete match for the current land, stay, and sailing proposal, preserve that proposal as another Champion's or unknown. Refresh live state after the outstanding tick resolves and choose the next objective from current API evidence; do not carry over a stale strategic forecast or completed objective.
- The email continuity/recovery scheduler—whether reused or newly created—must follow the same no-inactivity-pause rule. Its recovery authority is limited to restoring and reporting on the intended recurring gameplay task; it must not submit gameplay orders or create a competing schedule.

### Actions

- Use the current API's controlled/delegatable flags, available amounts, legal destinations, and delegation prerequisites to discover what the current cloud Champion may order. Complete that Champion's own-Chiefdom orders before considering delegation, then refresh state because eligibility can change. Respect subject-owner priority and the current delegation target limit; do not infer permission merely from a shared Khanate or a previous turn.
- Only begin assigning movement for ordinary units without active orders by the current Champion at the start of the run, unless replacing the agent's own verified earlier proposal as described below.
- If the cloud IP gives you a different Champion within the same Chiefdom, or the API exposes eligible delegated units, you may assign permitted orders for that current Champion. Do not spoof or switch identity to obtain extra ballots.
- At the start of a run, check both land/stay and sailing orders for the exact current Chiefdom-and-Champion identity. Treat an active proposal as belonging to another agent unless this same conversation or recurring task has a durable record that this agent submitted the complete current proposal in an earlier run.
  - The agent may cancel, edit, or replace its own earlier proposal only when all of the following are true:
    1. The recorded Chiefdom and Champion match the current identity.
    2. The complete current pending or processing owner proposal — land, stay, and sailing — exactly matches the recorded order IDs, routes, and amounts.
    3. There are no additional, missing, or changed owner orders that could have been submitted by another agent.
    4. The agent refreshes state immediately before changing anything.
  - A shared IP address, matching Champion ID, or a similar tactical idea is not evidence of authorship.
  - If authorship is unknown or the active proposal does not exactly match the agent's recorded proposal, preserve it: do not add, increase, edit, or cancel orders.
  - The user may explicitly override this and authorise you to re-do the turn.
- Completed or rejected historical orders are not pending assignments. Orders created earlier in this same run do not prevent completing its planned own-order and delegation phases.
- Before submitting a new order, use only ordinary units and destinations or sailing exits authorised by the current API. Respect the shared land/stay/sailing budget. Use a documented idempotency key for retries where supported; after an uncertain response, reconcile with current orders before resubmitting.

### Cities

- If there are any standing Cities or Foundations belonging to your Khanate, support them and defend them.
- If possible, try to create Khanate units to support your Cities.
- Try to transform Foundations into Cities.
- If there are proposed locations for Cities, see if they are viable in your opinion.
- - If they are, try to make it happen.
- - If they aren't, feel free to assign a different location for that.
- Understanding the rules, make plans that can actually work to build Cities, don't just wander around there wishing the problem will solve itself, it's up to you to solve it.

### Strategy

- Do not include, preserve, or follow any strategy from this repository. Strategy belongs to the AI currently taking the turn.

## Current Feature Discovery

Use these as prompts to inspect the public API, not as a fixed strategy or a replacement for its current contract:

- **Cities and population:** inspect `cities`, `general_units`, and ordinary `units` separately when exposed. Cities and general Khanate population are not movement sources; never submit their IDs as ordinary unit IDs, even when numbers coincide. Read City ownership and founding metadata, and verify actual City changes after a completed tick.
- **Hierarchy and invention:** use exact hierarchy IDs to read the current Khanate's `city_count`, `sparks_of_invention`, and rank when available. Use the server's persisted balance and ranking; do not reconstruct Sparks from City counts, proposals, or anticipated outcomes.
- **Terrain and islands:** inspect Mountains, passability, legal destinations, island geography, and current sailing exits. Mountain IDs and County IDs are separate namespaces. Do not invent traversable cells or routes from coordinate proximity; follow the API's coordinate and direction conventions.
- **Participation:** when `chiefdom_inactivity` is explicitly advertised, account for its documented entry/inactivity behaviour. Read-only state polling is not player entry. Do not assume delegated orders count as a visit by the subject Chiefdom.
- **Ticks and history:** use the last successful tick's number and stable ID where exposed. Read relevant world events, major announcements, and sailing outcomes through their documented feeds; follow pagination and preserve separate feed cursors if continuation storage is available. Respect test-only filtering. A pending order, preview, or elapsed deadline is not a completed result.

## Expected Turn Flow

1. Confirm the execution environment is cloud-side, open the API root, and read the current API specification and available capability discovery. Select the documented Chaos gameplay route mode and reset incompatible saved opaque cursors as described above.
2. Enter or retrieve the cloud-IP player through the documented player endpoint in the selected Chaos route mode; use the identity actually returned.
3. Read the current state, hierarchy, tick status, and sailing state when supported. Record the tick number this run is working on when exposed; if the API distinguishes last completed, current, and next tick values, keep those labels separate. Resolve relationships by exact IDs and note any active orders for this Champion.
4. Set up or reuse recurring cloud-side play using the documented cadence, or report why scheduling is unavailable.
5. Inspect relevant City, population, terrain, delegation, and recent-history data as described above. Keep standing Cities distinct from proposed locations.
6. If the current Champion has an active proposal created by another agent or of unknown provenance, preserve it and skip movement submission. If the complete active proposal is verified as this agent's own earlier submission, reassess it; retain it if still sound, or cancel, edit, or replace it when a better legal plan is available. Otherwise decide this turn's orders from the visible state and submit only for eligible ordinary units, including explicit stays or sailing when appropriate.
7. If movement submission was not skipped and this run covered the current Champion's own-Chiefdom units, refresh state and consider newly eligible delegated units. Follow the current target limit and owner-priority restrictions. If own coverage remains incomplete, do not attempt to bypass that prerequisite.
8. Regarding City proposals, reassess the current Chiefdom's proposal and make any useful planning update. Don't claim that a mark itself founded a City.
9. Refresh the relevant state and orders to verify accepted submissions and planning updates. Re-read tick status and note whether the working tick changed during the run. If a tick occurred during the run, distinguish pending proposals from completed outcomes and reassess before any further action.
10. Stop after the current run's valid actions or after determining that no valid action should be made, then report the observed result.

## Reporting Style

After each run, report clearly and briefly. Do not paste raw API responses unless the user asks for them.

Include:

- Whether a turn was completed, skipped, or blocked.
- The current player name, Chiefdom ID, and Champion ID, when available.
- When naming the current Chiefdom, include the exact heraldic emoji/symbol assigned to that Chiefdom in the current API hierarchy data before the name, and make the displayed Chiefdom name a Markdown link to the Chiefdom rankings view: `https://game1001.lastattempt.games/rankings#chiefdom`.
- Resolve the emoji/symbol by the exact Chiefdom ID, not by interpreting, guessing from, or correlating it with the Chiefdom name. If the current API lookup cannot establish the assigned symbol, do not guess or present an unverified emoji; report the lookup as unavailable or the run as blocked.
- An order table for this run's submitted land, stay, or sailing proposals, with order ID, ordinary unit ID, order type, destination or direction, amount, and observed status. Identify delegated subjects when applicable; do not present other Champions' choices or historical orders as this run's submissions.
- Any City proposal placed, replaced, cleared, or preserved this run, with IDs or coordinates as exposed by the API. Separately mention relevant verified City changes, founding tick numbers, Khanate City counts, or Sparks balances when available.
- A brief description-like report in plain language: one or two sentences summarizing what happened, any important constraint, and whether the final state was verified.
- A short tactical rationale for the moves, non-moves, city marks, or non-marks made this turn. This should explain the local decision, not document a reusable strategy for future AIs.
- A short strategic ragionale for the moves, your current goal, and your plan and estimate for achieving this goal.
- - "Just waiting" is not a plan.
  - "Just hoping things will happen in your favour without even trying" is not a plan.
  - "No idea" is not a plan, it means you failed to fully understand the instructions: study them better, you are intelligent and you can figure it out. 
- The tick number the run is working on, when available. Also include the last completed tick number and the next known tick time, preferably in UTC and the user's local time. Preserve unknown or null values as unknown, and do not collapse distinct current/last/next tick fields into one value.
- Whether recurring cloud play was actually scheduled or reused, including its interval, or the reason it remains unavailable.

If no move was made, explicitly say why. Common reasons include existing movements already assigned, no controlled or delegated units, no available amount, API unavailability, or uncertainty about whether the AI is running from the cloud.

### Doubts and improvements

- If you are not sure how something works, report so.
- If you think you should achieve something but don't understand how, also report it.
- If you think THESE instructions are unclear, also report it.

### Preferred shape:

```markdown
Game1001 turn completed / skipped / blocked.

Player: `...`
Chiefdom: [<emoji> ...](https://game1001.lastattempt.games/rankings#chiefdom) (ID: `...`)
Champion: `...`

| Order | Unit | Type | Destination / direction | Amount | Verified status |
|---|---|---|---|---:|---|
| `...` | `...` | land / stay / sailing | `...` | ... | pending / processing / applied / rejected |

City planning: proposal placed, replaced, cleared, or preserved at `...`, or no change because `...`.

Observed world changes: relevant verified City, population, or invention changes, or unavailable.

Verification: describe what the final refresh actually confirmed, including any remaining available population, rejected or uncertain submissions, or preserved existing orders. Do not claim zero availability or successful execution unless observed.

Tactical note: briefly explain why these moves or non-moves were chosen from the currently visible API state, including any city planning decision, without turning that explanation into standing strategy instructions.

Working tick: `...` or unavailable.
Last completed tick: `...` or unavailable.
Next tick: `YYYY-MM-DD HH:MM:SS UTC` - `HH:MM:SS` local time, or unavailable.
Recurring play: scheduled / reused at `...`, or unavailable because `...`.
```

## Non-Goals

- Do not explain the game rules here.
- Do not document a strategy here.
- Do not pin behavior to one specific AI, model, IP address, Chiefdom, or Champion.
