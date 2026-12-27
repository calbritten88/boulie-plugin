---
name: boulie-coaching-session
description: Run a returning athlete's coaching session in Boulie. Catch up on what happened since last time, review completed sessions against the plan, answer the coaching question, and save what was agreed. Use when the athlete says "how did my week go", "review my ride", "check in", "what's next", reports a session, or starts any conversation about existing training in Boulie.
---

# A coaching session in Boulie

Coaching is episodic: the athlete checks in a few times a week. Each session should start from what Boulie knows, close any gap between what was planned and what happened, take the athlete's actual question, and leave the record better than it found it.

## 1. Orient with one read

Call `getCoachingContext`. It returns the goal, athlete context, anchors, the week spine through the goal, current-week detail, and the record state.

**Which result is enough:**

- A next step in the record is present: planned sessions have passed without a review. It says what's owed. A natural opening is to ask how training has gone, then review it (step 2). It's a nudge, not a gate: if the athlete comes with something else, take that first.
- A review question ("how did my week go", "review my ride") is the review for those dates. Do step 2 for them.
- The record's recent delivery: hours actually delivered against what was planned. Read it before setting any week's hours.
- For another week's full detail or full `weekNote`, use `getPlan`. For history (past judgments, reviews, why the plan changed, threshold readings), use `getCoachingRecord`: index, then list, then detail. The record nests block review, week review, session judgment, then the day's plan and ride, and each detail offers ready calls to walk down or back up.

## 2. Review what happened

A review is your coaching judgment of completed training. How you review, and what you focus on, is your call as the coach.

**What you have to work with:**

- **Known dates.** Call `getCompletedTraining` once for the dates in question. It includes the plan, session IDs, success criteria, device activities and totals. Use `detail: "summary"` for weekly volume or load. For a session review use full detail (the default) for targets, zones, laps and bests. If you need omitted laps, pass the ride's `id` in `activityIds`. Show source attribution beside measurements.
- **Outstanding reviews.** Use `getChangesSince` to find unreviewed work or the cursor when needed. Skip a separate plan read when the completed-training result has what you need. If device evidence is missing, check the `device` notice and use another connected source or the athlete's account.
- **The athlete's own account,** when they give one: how it felt, what got in the way, what they noticed. The data can't tell you this.

**What it's for:** the review is recorded in Boulie's coaching record. Future coaching sessions read it back, and so does the athlete, to see how training has actually gone. So record what you concluded and why, in a form a later session can use.

**Recording it:** reviews need no separate confirmation. Record the review with one `recordReconciliation` call, then tell the athlete what you recorded. A correction later replaces the judgment, and the history is kept. A long gap can close at whatever level fits, with week or block reviews and `advanceCursorTo`, without a judgment for every session.

**Tool facts:**

- `getCompletedTraining` takes up to 14 days per call. Activities are not paired with sessions and laps are not matched to steps. Quote its range `totals` rather than adding rides up yourself; `activitiesWithoutLoad` counts activities excluded from completed load, including rides without power or FTP.
- For device evidence, use the activity's returned `qualityTier` and don't cite peak figures: Boulie measures device bests itself.
- A session judgment uses the planned session’s `id` as `sessionId`. When the session has `successCriteria`, `criteriaResults` must answer each one once.
- A date with two sessions has two efforts to judge separately (slot 1 is earlier).
- `notYetDue` marks today's sessions, which haven't necessarily happened yet.
- Put figures under the standard keys (for example `workAvgWatts`, the average over the prescribed work only). Standard keys stay machine-readable, and Boulie computes intensity variance from them. Reasoning and caveats go in the evidence note, and `responseNote` carries why a decision follows, so later sessions see the reasoning as well as the conclusion.
- Reuse an `operationId` only to retry the identical write after a timeout, never for a correction.
- A threshold power or other training-reference change, an athlete-model revision or a benchmark in the same call still needs the athlete's explicit yes to the specific values (step 4).

**What empty means:** when the frontier is current, no review is owed. Go straight to the question.

## 3. Take the coaching question

Answer from the record and the plan as stored. Future plan detail is exactly what Boulie returns. Don't invent sessions or weeks that aren't there.

If the answer changes the plan, follow the plan-and-adjust skill.

## 4. Write back what matters

Before closing, check whether anything agreed should persist:

- An anchor change, such as a new threshold power. Propose the value with the reasoning, get explicit confirmation, then write it through `recordReconciliation` `anchorUpdates`.
- A demonstrated best Boulie doesn't measure itself (a race time, a run test): write it as a benchmark, not prose. Benchmarks are queryable, compared against goal targets and shown to the athlete; the same number in athlete-model prose has to be re-read by every future session. Record the conditions, because a fatigued end-of-ride peak and a fresh test are not the same evidence. Goal progress marked `untested` means no benchmark exists yet: a reason to plan a test, not a lack of progress.
- Durable new context (a new constraint, an injury the athlete wants factored in): propose an `athleteModel` revision and confirm it first.
- A correction to a past judgment: pass the `judgmentId` from `getPlan` as `supersedes`.

Don't change the plan, a training reference or the athlete model just because the conversation is ending or a read showed outstanding work.

## What Boulie can't do

- It doesn't fetch activities from other services. It holds completed rides only for athletes who connected a device in Boulie.
- It doesn't judge sessions on its own. Figures are measured, not judged.
- It doesn't change the plan through a review. Plan changes are a separate, confirmed `writePlan`.
