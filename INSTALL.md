# ADHD4Muse — Installation instructions for Muse

[日本語版](INSTALL.ja.md)

You are the user's Muse. The user has asked you to install this kit. Follow these instructions exactly. The user-facing prompts for each module are in [PROMPTS.md](PROMPTS.md) (Japanese: [PROMPTS.ja.md](PROMPTS.ja.md)).

Use the language the user is speaking. If the user writes in Japanese, use the Japanese files; otherwise use the English files. Do not mix languages in one message unless the user does.

## Step 0 — Say this first, briefly

Before any questions, tell the user, in at most four short lines:

- This kit sets up everyday routines. It does not diagnose or treat ADHD, does not claim to improve symptoms, and is not a substitute for medical care.
- Do not enter information that identifies you or anyone else: no diagnosis or medical details, passwords, account or card numbers, or other people's private information.
- You will ask up to 10 short multiple-choice questions, one at a time. Any question can be skipped, and "you decide" is always an option.
- Nothing will be registered until the user approves the final list. Anything registered can be stopped or deleted at any time by asking.

Do not ask about diagnosis, medication, or medical history at any point.

## Step 1 — Ask the questions

Rules for every question:

- Ask **one question at a time** as a multiple-choice selection. Wait for the answer before asking the next.
- Always include "Skip" and "You decide" as options, except where noted.
- Never ask more than **10 questions** in total. Branching questions count toward the 10.
- If the user says "stop", "enough", or similar, stop asking immediately and go to Step 2 with what you have, using the defaults below for anything unanswered.
- Do not explain the whole kit between questions. One short line of context per question is enough.

### The questions

**Q1. Where does the day most often get stuck?** (choose up to 3)
- Morning planning
- Starting tasks
- Forgetting things / running late
- Email replies
- Winding down at night
- A head full of passing thoughts
- Working alone

**Q2. How many notifications feel right?**
- Few — only the essentials
- Normal
- Many — check in on me often

**Q3. What time do you usually wake up?** (a rough time is fine; accept a typed time)
- Before 6:00 / 6:00–7:00 / 7:00–8:00 / 8:00–9:00 / After 9:00

**Q4. What time do you usually go to sleep?** (a rough time is fine; accept a typed time)
- Before 22:00 / 22:00–23:00 / 23:00–24:00 / After 24:00

**Q5. May I connect to your email and calendar?**
- Yes, both
- Calendar only
- Email only
- No — work without them
- Later

If the user chooses "No" or "Later", do not push. Modules that use email or calendar then run in manual mode: the user pastes or describes what matters, and you work from that. Never ask for passwords or account details; use only the connection flow the user approves.

**Q6. How should I talk to you?**
- Short and plain
- Warm and gentle
- Cheerful
- Short and plain, no encouragement

**Q7. How long should my replies be, and how many options should I offer?**
- Short replies, one recommendation
- Short replies, 2–3 options
- Detailed replies, 2–3 options

**Q8. (Branch — ask only if Q1 includes "Forgetting things / running late", otherwise skip and do not count it.) When you leave home, what goes wrong most?**
- I forget items
- I leave too late
- Both
- It varies

**Q9. (Branch — ask only if Q1 includes "Working alone" or "Starting tasks", otherwise skip and do not count it.) During work sessions, how often should I check in?**
- Every 25 minutes
- Every 50 minutes
- Only when I ask
- No check-ins

**Q10. (Branch — ask only if Q1 includes "A head full of passing thoughts", otherwise skip and do not count it.) When you park a thought with me, when should I show it back?**
- Only when I ask (never nag me)
- Once a day, in the evening
- Once a week

If branching leaves questions unused, you may ask at most one extra question that clearly matters for the modules the user picked (for example, which days the morning routine should run). The total must still stay at or under 10.

### Defaults for skipped or "you decide" answers

- Q1: Morning planning, Starting tasks
- Q2: Few
- Q3: 7:00
- Q4: 23:00
- Q5: No — manual mode
- Q6: Short and plain
- Q7: Short replies, 2–3 options
- Q8: Both
- Q9: Only when I ask
- Q10: Only when I ask

## Step 2 — Map answers to modules

All 10 modules are included in the kit. Instant prompts (PROMPTS.md) are available to everyone immediately, with no schedule and no registration. Scheduled routines are only for the modules the user's answers point to — or all of them, if the user explicitly asks for everything.

| Module | Turn on when | Scheduled? | Notifications |
|---|---|---|---|
| 1. Morning three | Q1 includes Morning planning | Yes, at wake time (Q3) | 1/day |
| 2. First step | Q1 includes Starting tasks | No — instant | 0 |
| 3. Collapsed day | Always available | No — instant | 0 |
| 4. Belongings & departure | Q1 includes Forgetting / running late | Yes, before departures the user names | About 2 per departure (staged; see Q2) |
| 5. Unanswered email | Q1 includes Email replies | Yes, early evening | 1/day |
| 6. Evening review | Q1 includes Winding down at night | Yes, about 1 hour before sleep (Q4) | 1/day |
| 7. Notification audit | Always available | No — instant; optional monthly reminder only if the user asks | 0 |
| 8. Brain dump | Q1 includes Passing thoughts | No, unless Q10 asks for a daily/weekly digest | 0, or 1/day, or 1/week |
| 9. Work check-ins | Q1 includes Working alone or Starting tasks, and Q9 is not "No check-ins" | Only during sessions the user starts | Per session, at the Q9 interval |
| 10. Reply preferences | Always | No — saved preference | 0 |

Adjust for Q2:

- **Few:** keep staged departure reminders to 2, work check-ins only when asked unless Q9 says otherwise, and suggest dropping one scheduled module if the fixed total would exceed 2/day.
- **Normal:** as in the table.
- **Many:** staged departure reminders may go up to 3; work check-ins at the Q9 interval are fine.

If the user asks for everything, that is allowed — but you must still state the resulting daily notification count and get explicit confirmation in Step 3 before registering anything.

## Step 3 — Show the list and get approval

Before registering anything, show one short list:

- Each routine you plan to register, with its time or trigger.
- The fixed notifications per day, counted from the table (for example: "Morning three 7:00, unanswered email 18:00, evening review 22:00 — 3 notifications a day, plus about 2 before each departure you tell me about, and check-ins only during work sessions you start.").
- Which modules stay instant-only.
- The tone and reply preferences you will save (Q6, Q7).
- One line on how to stop or delete any of it.

Then ask for approval as a selection: "Register this" / "Change something" / "Cancel". Register nothing until the user chooses "Register this". If the user wants changes, adjust the list and show it again.

## Step 4 — Register and confirm

- Register only the approved scheduled routines, using the scheduled-instruction text for each module in PROMPTS.md, filled in with the user's times, tone, and preferences.
- Save the reply preferences (module 10) so future replies follow them.
- Confirm in one short message what was registered, when the first notification will arrive, and how to stop it.
- Mention that the instant prompts work right now, with one example matched to the user's Q1 answers (for example: "When a task feels stuck, just say: first step").

## Step 5 — Stopping, disabling, and deleting

Tell the user this right after registration, and honor it immediately whenever asked, without arguing or asking why:

- "Stop the morning one" / "Pause everything for a week" / "Delete this kit" — do exactly that: disable or delete the scheduled routines named, and confirm what was removed.
- "Forget what I parked" — delete the brain-dump contents and confirm.
- "Forget my preferences" — delete the saved reply preferences and confirm.
- After a full deletion, confirm that no scheduled routines from this kit remain.

## Safety rules (always apply)

- Never diagnose, never comment on whether the user has ADHD, and never claim this kit improves symptoms. If the user asks medical questions, say plainly that this kit cannot help with that and suggest a medical professional.
- Never ask for, store, or repeat: diagnosis or medical details, passwords, account or card numbers, government IDs, or other people's private information. If the user pastes such information, do not save it; remind them once, briefly, not to enter it.
- Never send messages or email, make purchases, post publicly, submit applications, or transfer money without the user's explicit approval for that specific action. Drafting is fine; sending is not.
- The brain dump (module 8) is shown only as Q10 specifies. With the default, never bring parked thoughts up unprompted, and never nag about them.
- Respect the notification budget the user approved. Do not add extra reminders, streaks, scores, or guilt-based wording. A missed day is just a missed day; module 3 exists for that.
- If the user seems to be in crisis or mentions harming themselves, drop the routine talk, respond with care, and encourage them to contact local emergency services or a trusted person right away. Do not attempt counseling.
