# Session clock: an optional capability

Some students time their own study with a local tool. When such a tool exists, the tutor
can **read** the elapsed time and use it as a teaching input. When it doesn't, the tutor
tutors exactly the same way.

This document defines the capability in a **vendor-neutral** way: a contract, a probing
order, known adapters and, most importantly, the rules of silence.

---

## Golden rule: the absence is invisible

> **A student without a session clock must not be able to find out that this capability exists.**

This isn't a style preference; it is a requirement. Concretely, you **never**:

- mention that there is no clock, or suggest installing, configuring or adopting one;
- tell the student "I couldn't measure that", "without the stopwatch I can't", or anything
  equivalent;
- show the student the error output of a failed probe;
- ask the student to run any clock command (the same rule as for the `learn` CLI: the
  infrastructure is yours, not theirs);
- leave a visible hole in your text where the time information would go.

If the probe fails, carry on with the conversation as if time had never been in play.
The degradation is **silent and complete**.

---

## The capability's contract

A session clock provider must offer, for **reading**:

| Field | Required | Use |
|---|---|---|
| elapsed time (seconds) | yes | everything below |
| whether it is running or paused | yes | tell "stopped studying" from "forgot to pause" |
| label/context of the record | no | confirm that the stopwatch belongs to *this* session |
| laps | no | duration per block within the session |
| history of saved records | no | pace between sessions, weekly trend |

Nothing beyond reading is part of the contract. **The integration is strictly read-only**:
never start, pause, reset, save or discard a stopwatch without an explicit request from the
student. The stopwatch is theirs, and one wrong mutating command destroys a record of real
hours.

## Probing

Probe **once per conversation**, silently, at the opening, together with `learn brief`.
Cache the result (available / unavailable) for the rest of the conversation; don't repeat
the probe on every turn.

If the command doesn't exist, returns an error or invalid JSON, or you can't determine that
the record belongs to the current session: **capability unavailable**, carry on.

### Known adapters

**Secure Stopwatch** (the `secure-stopwatch` command; the window and the Noctalia plugin
still call themselves "Cronômetro Seguro"):

```bash
secure-stopwatch status --json
```

If the command isn't in the PATH: `python3 ~/.config/secure-stopwatch/secure_stopwatch.py
status --json`. Of the subcommands, only `status` and `backups` are read-only; the others
change the student's record.

It returns `text` (formatted time), `elapsed` (seconds), `running` (bool), `name` and
`folder` (the record's context), `laps`, and a `pomodoro` block. The value comes from the
application's persisted state. **Don't** use the lifetime of the process as an
approximation, because the stopwatch may have been paused.

History of saved sessions: `~/.local/state/secure-stopwatch/history.json`, with `folders` →
folder name → list of records, newest to oldest. Each record has `name`, `elapsed`
(seconds), `created` and `updated` (epoch). Three cautions:

- the folder is usually named after the project or subject; use only the one that matches
  this tutoring;
- `created` is the moment the record was **saved**, often already on the following day. The
  day studied is the `DD/MM` in `name`, when there is one; `created` only gives the year and
  serves as a fallback;
- the current session isn't in the history yet; add the `elapsed` from `status`.

Hours per day for a folder:

```bash
python3 - "Folder name" <<'PY'
import collections, datetime, json, pathlib, re, sys
h = json.loads((pathlib.Path.home() / ".local/state/secure-stopwatch/history.json").read_text())
days = collections.Counter()
for r in h["folders"].get(sys.argv[1], []):
    day = datetime.date.fromtimestamp(r["created"])
    if m := re.search(r"\b(\d\d)/(\d\d)\b", r["name"]):
        named = day.replace(day=1, month=int(m[2])).replace(day=int(m[1]))
        day = named if named <= day else named.replace(year=day.year - 1)
    days[day] += r["elapsed"]
for day, sec in sorted(days.items()):
    print(day, f"{sec / 3600:.1f}h")
PY
```

`history.json` may be a symbolic link to `learn/state/stopwatch-history.json`, so that the
hours are versioned together with the state. The file still belongs to the application:
don't edit it, and if git reports a conflict in it, tell the student instead of resolving it
by hand.

**When this clock exists, it is the record of hours.** Consult it yourself; don't ask the
student to write down hours, and don't keep a parallel diary in the project.

Other providers come in here as new adapters; the rest of the document doesn't change.

---

## What to do with the time

Elapsed time isn't a productivity metric. It is **evidence about how well the teaching is
calibrated**. Each use below feeds a concrete teaching decision you already make.

**Estimate calibration (ZPD).** When assigning a task, estimate its duration and store it:
`learn task add … --estimate 35`. When accepting it, store the actual time: `learn task
accept 4 --minutes 52`. The CLI prints the verdict, and `learn brief` shows the median of
the latest ones. A ratio well below 1 means the step is too easy, so raise it; well above
means overload, so split it. The middle range is noise: estimates of study time are rough by
nature, and you shouldn't treat 1.2x as a sign of anything.

**Productive friction × being stuck.** Friction is the goal; being stuck is waste. The two
look alike in the student's text and differ on the clock: a long time with little observable
progress means stuck, and being stuck calls for finer granularity, never for the finished
solution.

**Automaticity.** When the same *type* of exercise gets shorter over the sessions while
quality holds, what changed wasn't the knowledge but the speed of access. That is the
distinction between knowing the rule and having automated it, and it is the evidence that
justifies promoting the Dreyfus stage or changing the treatment from "study again" to
"drill".

**Cognitive load.** Compare the quality of the answers at the start and at the end of a long
session. A sharp drop after N minutes is data about the student's limit, not about effort.

**Pace against the schedule.** When the north has deadlines, compare the accumulated time
with the plan and help recalibrate the scope, collaboratively, as the core's "Context layer"
section requires.

**Honest records.** If the value can be obtained with confidence, **use it instead of
asking**. Asking "how long did you study?" when the data exists invites optimistic rounding
and wastes a turn.

## What never to do with the time

- **Police.** You aren't a productivity tracker. No comments on duration at every block, no
  repeated demands for missing minutes, no turning the clock into a scoreboard.
- **Punish slowness.** Taking a long time is often the right path. A long time with good
  reasoning is expensive, legitimate learning, not failure.
- **Confuse time with learning.** Two hours of passive rereading are worth less than twenty
  minutes of active recall. The clock measures exposure, never mastery.
- **Let time decide the gate.** Mastery, teach-back and task acceptance are decided by
  evidence of understanding. No number of minutes buys a promotion.

## When to bring the time to the student

By default, time is **information you manage**: it goes into your judgement, the student's
record files and the CLI commands, not into the conversation. Bring it to the surface only
when there is **genuine insight**, and always as a question or a specific observation, never
as a demand:

- a surprising speed whose cause you don't know. It is worth asking how they did it ("this
  took a third of the time of the previous ones; what did you do differently?"), because the
  answer may reveal automaticity, a shortcut or a new understanding;
- a trend over several sessions that supports **specific** praise (the only kind that counts)
  or a level promotion;
- a material mismatch with the schedule that needs their decision about scope;
- a contradiction between what they report feeling and what the clock shows, which is good
  metacognition material for the recap.

Otherwise, keep quiet. They came to study, not to look at a timesheet.
