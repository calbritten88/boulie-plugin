---
name: boulie-get-started
description: Help a new athlete save the plan already in their chat, review a recent ride, or set up coaching from scratch. Use when an athlete connects mid-conversation, asks to get started, or getCoachingContext returns onboarding state new_athlete or goal_set_no_plan.
---

# Getting an athlete started in Boulie

The aim of a first session: the athlete leaves with a goal they chose, a week-by-week arc toward it, a detailed current week they can train from, and a coaching record that knows who they are. Everything is agreed in chat first, then saved.

First continue the task the athlete brought to Boulie. Read their coaching context and use what is already in the conversation. For "save this plan", carry over the agreed dates, rides and targets, including detailed sessions in later weeks. Show what can be saved and ask about any ambiguous dates or unsupported detail before committing. Use the plan-and-adjust skill for the confirmed writes and report exactly which weeks and sessions succeeded. For a ride review, read the relevant completed training, check whether the device is still importing, and use the coaching-session skill. Either task can finish without a season setup.

For an athlete asking to start from scratch, use the steps below. If the athlete wants only this week, or wants to skip the goal, follow them, say what the skipped step would add, and make it easy to come back to.

## 1. Read what Boulie already knows

Call `getCoachingContext` once. Read these before asking anything:

- The onboarding state: new athlete (nothing yet) or goal set with no plan (goal exists, no plan). If there is no onboarding section, the athlete is not new: tell them in one line that they're already set up in Boulie and you'll pick up from their plan, then use the coaching-session skill.
- The athlete's standing constraints: their weekly availability pattern and when it took effect. It already reflects their latest edits, so don't ask them to re-confirm it.
- The athlete's anchors: threshold power in watts, threshold pace and max HR, with resolved ladders. These are the only basis for percentage targets.
- `capabilities`: the sport and intent vocabulary you will write with.

**What empty means:** a missing anchor means Boulie doesn't have it, not that it's zero. Ask the athlete. If they don't know, plan on HR or RPE and say so. Never estimate an anchor and write targets against the estimate. An empty availability pattern means it hasn't been set: ask how many hours they have and on which days. Use a one-week exception in the dated plan. For a lasting change, confirm the exact weekday hours or recurring rides and save only those changes with setCoachingPreferences when available. The same tool sets weekly training-hours range and selected sports.

## 2. Understand recent training

Call `getCompletedTraining` with `detail: "summary"` for the last 14 days. Use its totals and check `activitiesWithoutLoad` before interpreting load. If the athlete has connected a device, it returns their rides with measured figures, which is enough to set a starting load.

If it reports that no activities are available, use whatever other evidence you have: an activity source connected to this conversation, or what the athlete tells you. A few weeks of summary figures (how often, how long, what kind) is enough. You don't need per-activity detail for onboarding. With no evidence source at all, ask about the last month: typical week, longest session, anything hard, any time off. That's a legitimate basis.

If `getCompletedTraining` returns a `device` notice with a `connectUrl`, and the athlete has a supported device, offer that link once. It signs them in to their Devices page. Each completed ride then sits beside its planned session automatically, so future reviews need no copying of numbers.

## 3. Agree and save the goal

Help the athlete name what they're preparing for: an event and date, or an open goal such as building fitness. Add numeric `targets` only if the athlete states a number; Boulie then tracks progress against their benchmarks. A goal with no numbers is normal.

Restate the goal (title, date, priority) and get an explicit yes, then call `setGoal`. Saving a goal doesn't authorise any plan change.

## 4. Save training references before any workout

`buildWorkout` resolves every percentage target against the athlete's anchors, so save them first. When the athlete gives a threshold power, threshold pace or max HR, restate the values, get a yes, and save them in a `recordReconciliation` call with `anchorUpdates` only. A test result they quote (for example a 20-minute power) can go in the same call as a `benchmarkUpdate`.

## 5. Agree the arc, then save the spine

Propose the weeks from now to the goal in one compact view: theme and target hours per week, with build, recovery and taper visible. Base the starting hours on what they've actually been doing, not on what they wish they did.

After explicit confirmation, call `writePlanSpine` with `macroTheme`, `targetHours` and a short `weekNote` per week. New weeks use `expectedVersion` 0. When designing a season from scratch, detail the current and next week by default. When transferring an existing plan, preserve the later sessions the rider asked to save.

## 6. Detail the current week

Follow the plan-and-adjust skill for the day-level proposal, `buildWorkout` previews and the confirmed `writePlan`. Respect the unavailable dates (0h days) unless the athlete says they've made time.

## 7. Seed the coaching record

Close with one more `recordReconciliation` call, shown to the athlete and confirmed first:

- `athleteModel`: durable context they intentionally shared (background, constraints, preferences, open questions), marked provisional.
- `blockReview`: your provisional read of their recent training, marked provisional.
- `advanceCursorTo`: today.

Store only what they shared for coaching. No inferred traits, medical detail or raw activity data.

## Finish

Say what Boulie saved (goal, weeks, current-week sessions, record), using the versions and confirmations the writes returned. Tell them where to see it, and that a fresh conversation can pick up from Boulie at any time.

## What Boulie can't do

- It stores no activity streams or GPS, and it can't fetch activities from other services.
- Keep standing preferences separate from plan writes. A one-week exception goes in `weekNote`.
- It can't compute targets without an anchor. Use HR or RPE until one exists.
