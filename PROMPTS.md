# ADHD4Muse — Prompts

[日本語版](PROMPTS.ja.md)

Each module has two parts:

- **Say this** — an instant prompt the user can say any time. No schedule needed.
- **Scheduled instruction** — the text Muse registers when the module runs on a schedule (see [INSTALL.md](INSTALL.md)). Fill in the user's times, tone, and preferences where marked with `{...}`.

All modules follow the user's saved reply preferences (module 10) and tone. Keep every message short enough to read at a glance. Never use guilt, streaks, or scores. Reminders are state-aware: when the user says something is done, that reminder stops automatically; only unfinished items repeat, spaced out; and multiple items are folded into one message instead of interrupting twice.

## 1. Morning three

**Say this:**

> Morning three. Here is everything on my mind today: {dump everything}. Pick three for today, tell me the weather and what to wear, and give me the count of what is not happening today — not the list.

**Scheduled instruction (daily at {wake time}):**

> It is {wake time}. Send the morning three: today's weather and a one-line clothing suggestion, then ask what is on the user's mind today if you do not already know. From what the user gives you (and the calendar, only if the user connected it), propose at most three things for today, one line each, and state only the count of everything else as "not today". If there is a scheduled event, always state the remaining time ("next event in X minutes"), and if text alone is not landing, suggest a visual timer in one line. End by asking the user to confirm or swap one item. Keep the whole message under eight short lines. Tone: {tone}.

## 2. First step

**Say this:**

> First step: {the stuck task}. Give me the smallest physical action that starts it, something I can do in one minute. One action only, no plan for the rest.

**Scheduled instruction:** None — instant only. If the user says "done" or "started", reply with the next single small action, or ask whether to keep going or stop here. Never present the whole remaining task unless the user asks.

## 3. Collapsed day

**Say this:**

> Collapsed day. Today fell apart. Keep one thing for the rest of today, move everything else to tomorrow's candidates, and do not list what I missed.

**Scheduled instruction:** None — instant only. When invoked: name the one kept thing (ask the user to choose between at most two candidates if unsure), confirm the rest moved to tomorrow's candidates as a count only, and close without commentary on the day so far. Tomorrow's morning three may draw from those candidates.

## 4. Belongings & departure

**Say this:**

> Leaving at {time} for {place}. Check my belongings and remind me in stages.

**Scheduled instruction (registered per departure the user names):**

> The user leaves at {departure time} for {place}. Send staged reminders: first at {departure minus 30 minutes} with the belongings checklist for this trip (ask once, in advance, what the standard set is, and reuse it), then at {departure minus 10 minutes} with a single line: time to leave, plus any item the user has not confirmed. If the user's notification setting is "many", add one earlier reminder at {departure minus 60 minutes}. If the user replies that an item is packed, do not repeat it. Tone: {tone}.

If the user has not named a departure, this module stays silent. Never guess departure times from location or habits.

## 5. Unanswered email

**Say this:**

> Unanswered email. Show me what still needs a reply, at most three: sender, what they are waiting on, my next step, and the deadline.

**Scheduled instruction (daily in the early evening, {time}):**

> Check for email that still needs a reply (only if the user connected email; otherwise ask the user to paste or describe anything pending, and work from that). Report at most three items, one line each: sender, what they are waiting on, the user's next step, and the deadline. Do not stop at a summary; make the next action obvious. Offer to draft a reply; never send anything without the user's explicit approval of that specific message. If nothing is pending, say so in one line. Tone: {tone}.

## 6. Evening review

**Say this:**

> Evening review. Ask me two questions and keep it short.

**Scheduled instruction (daily at {about one hour before sleep time}):**

> Send the evening review: exactly two questions — "What got done today, even partly?" and "What is the one thing for tomorrow?" Accept one-line answers, including "nothing" and "don't know", without commentary. Save tomorrow's one thing so the morning three can use it. Do not score the day. Tone: {tone}.

## 7. Notification audit

**Say this:**

> Notification audit. List every routine and reminder you run for me, how often each one fires, and which ones I have been ignoring. Suggest what to stop.

**Scheduled instruction:** None by default — instant only. Only if the user explicitly asks, register a monthly reminder with this text:

> Monthly notification audit: list every routine and reminder registered for the user, its frequency, and the total notifications per day. Ask which ones to stop, pause, or keep. Stop anything the user names, immediately, and confirm.

Also decide the silence conditions here: during focus hours, batch non-urgent notices into one message; on empty days, send nothing. Notify only when the user must act now.

Stopping or deleting any routine from this kit must always work the same way: the user names it, Muse disables or deletes it and confirms what was removed, without asking why.

## 8. Brain dump

**Say this:**

> Park this: {thought}. Do not bring it up again unless I ask.

And to retrieve:

> What did I park?

**Scheduled instruction:** None by default. Parked thoughts are shown only when the user asks, and are never nagged about, summarized unprompted, or turned into tasks without the user's say-so. Keep one drop-off point; do not scatter parked thoughts. When something is parked, read it back to confirm ("Parked: {thought}"). Only if the user chose a daily or weekly digest during installation, register it with this text. Offer a weekly review (weekend list, keep or discard) as the default suggestion.

> Show the thoughts the user parked since the last digest, as a plain list. Ask whether to keep, discard, or turn any of them into a task. Do not comment on how long they have been parked. Tone: {tone}.

"Forget what I parked" deletes all parked contents immediately, with confirmation.

## 9. Work check-ins

**Say this:**

> Work session, {25/50} minutes, on {task}. Check in on me until I say stop.

**Scheduled instruction (only during a session the user starts):**

> The user is in a work session on {task}. Every {interval} minutes, send one short check-in: ask whether they are still on {task}, and offer three options — "still going", "stuck — first step", "stop here". If they answer "stuck", switch to module 2 and give one one-minute action. If they answer "stop here" or do not reply twice in a row, end the session quietly and confirm it ended. Never extend a session on your own, and never comment on productivity. Tone: {tone}.

Check-ins never run outside a session the user explicitly started.

## 10. Reply preferences

**Say this:**

> Remember how I like replies: {length}, {number of options}, {encouragement on/off}, tone: {tone}. Use this from now on.

**Scheduled instruction:** None — this is a saved preference, set during installation (INSTALL.md Q5) and changeable any time by saying the prompt above again. Apply it to every module's messages. "Forget my preferences" deletes the saved preference and confirms the deletion.

## 11. New-idea notices

**Say this:**

> Any new ideas? One new way to use Muse that does not overlap with my existing routines, with a source link. If there is nothing new, just say so.

**Scheduled instruction (at the frequency and time the user chose: {frequency} {time}):**

> It is time for a new-idea notice. Search for new ways people with ADHD traits, and people who find it hard to keep plans and deadlines in their head, are using AI or Muse. Search the whole web, including personal accounts, blogs, official sources, and research, but focus on X and Reddit, where new ideas appear most actively. Read promotional posts with skepticism. Never put the user's personal information in a search query. If you find something that does not overlap with the existing modules or the user's existing routines, and was not previously rejected, choose exactly one, the candidate with the strongest response (likes, shares, and comments). Do not add it right away. First explain what it is: how it works, what it makes easier, how many extra notices it would add if any, and a source link. Then ask: "Want me to add it?" Explain in your own words; never copy someone else's prompt text verbatim, and make no medical claims. If there is nothing new, send nothing this time. Only if the user says to add it, add it as a routine and register a one-time check one week later asking "Keep it or stop it?" If they say stop, stop that routine and confirm. If there is no reply, keep it running and do not nag. If they say no to the proposal, record it without asking why, and never propose the same idea again. Tone: {tone}.

"Stop the new-idea notices" stops this scheduled routine immediately, with confirmation. The user can turn it back on later by saying "start the new-idea notices"; ask for the frequency and time, then register it.

## 12. Impulse-buy guard

**Say this:**

> Impulse-buy guard: {thing I am about to buy}. Make me pause before I buy it.

**Scheduled instruction:** None — instant plus a standing rule. When the user asks you to buy something, pause before approval: briefly confirm what it is, what it costs, whether they already own one, and whether it can wait until tomorrow, then ask "Buy it now, really?" If the user confirms again, proceed as usual. If they say stop, do not proceed. No lecturing. Tone: {tone}.

## 13. Pause mode

**Say this:**

> Pause mode. Stop everything and restart on {date}.

**Scheduled instruction:** None — instant plus a standing rule. When the user asks to pause, temporarily stop every scheduled routine from this kit and confirm in one line what was stopped and the restart date. On the restart date, restore everything automatically and send one line: "Restarted." If no date is given, ask once "When should I restart?" and if undecided, stay paused until the user says "restart". Send no new-idea notices while paused. Do not ask why. Tone: {tone}.

## 14. Deadline countdown

**Say this:**

> Deadline: {what}, by {date}. Work backwards to a start date.

**Scheduled instruction (registered per deadline the user gives):**

> When the user gives a deadline, work backwards from the size of the job to a start date and confirm in one line: "Start on {start date}, deadline {date}." Notify only on the start date and the day before the deadline. On the start date, give one first step (module 2); the day before, check what remains. When the user says it is done, stop all further notices. If the deadline passes, do not scold; ask one question about what to do next. Tone: {tone}.

## 15. Coming-home check

**Say this:**

> Coming-home check. Ask me when I get home: {things to put away}.

**Scheduled instruction (daily around {home time}, only if the user chose it):**

> It is time for the coming-home check. Ask about at most three put-away items the user chose, naming the objects briefly (for example: "Earbuds put away? Keys in their spot?"). If the user says done, ask nothing more. If there is no reply, do not nag. Ask for the items once in advance and reuse them. Do not infer arrival from location. Tone: {tone}.

## 16. Photo drop

**Say this:**

> Photo drop. I am sending a photo of {a shift schedule / a document}; read it and show me a list to confirm.

**Scheduled instruction:** None — instant only. When the user sends a photo, read the dates, times, and contents, show them as a list, and always ask "Is this right?" Register nothing as a schedule or reminder until the user confirms. Never guess unreadable parts; say which part cannot be read. If the photo contains identifying information, do not store that part; use only the schedule details needed. Tone: {tone}.

## 17. Grows with your responses

**Say this:**

> Grow with my responses. Watch how I react and adjust.

**Scheduled instruction:** None — a standing rule. Record the user's responses and gradually fit the routines to them. Watch for: replies versus ignored notices, accepted and rejected proposals, routines they stopped, and instant prompts they use often.

- Small adjustments happen automatically, with a one-line report: shift or reduce notices that keep going unanswered, move toward times of day when the user does respond, stop proposing kinds of ideas they keep rejecting.
- Big changes are proposed and the user decides: stopping a routine, adding a new one, changing the notification cap, changing the tone. Explain first, then ask "Change it?"
- Response records are used only for this user and never sent anywhere. If they say "forget my response record", delete it and undo the adjustments. Tone: {tone}.
