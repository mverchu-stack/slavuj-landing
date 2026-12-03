# 02 · User journeys

**Project:** Slavuj
**Use:** these journeys are the input for the wireframes (03) and the acceptance criteria (05).
**Convention:** each journey has steps, emotion, friction, opportunity and one measurable success criterion.

---

## How to read them

Each journey describes the path from trigger to outcome, not the screen. The "feels" column decides whether the product gets used or abandoned: if the user feels they lost control, they do not come back.

Journeys marked with ★ define the MVP.

---

## J1 ★ First time, no signup

**Trigger:** someone shares the Slavuj link on Viber, or they see it in a school group.

| Step | What they do | What they feel | What they see | Friction | Opportunity |
|---|---|---|---|---|---|
| 1 | Taps the link | Curiosity, distrust | Empty chat with a contact named Slavuj | Cannot tell if it is a person or a bot | First message states what it is and what it is not, in one line |
| 2 | Types "hi" | Doubt | "I'm Slavuj. I help you not forget things. Send me an audio or type." | Does not know what to ask for | Concrete suggestion: "Try: 'dentist tomorrow at 9'" |
| 3 | Sends the first sentence | Expectation | Confirmation with what it understood | Afraid it saves the wrong thing | Show title, date and time before confirming |
| 4 | Gets confirmation | Relief | "Saved: dentist, tomorrow 9:00. I'll remind you 1 hour before." | None | Offer the second step: "Want me to tell someone?" |
| 5 | Closes the chat | Satisfaction | Nothing else | May forget it exists | Next-day welcome message with the brief |

**Success criterion:** 60% of new users create at least one reminder in the first session, unaided.
**What can go wrong:** the user types "hi" expecting a menu. If they get a menu, they leave.

---

## J2 ★ Audio capture with two events

**Trigger:** walking and remembering two things at once.

| Step | What they do | What they feel | What they see | Friction | Opportunity |
|---|---|---|---|---|---|
| 1 | Holds the mic | Rushed | "Recording 0:07" | Afraid it will not be understood | Confirm it was heard: "Got it" |
| 2 | Releases the audio | Insecurity | "I heard: Luka's appointment Thursday 14:30, and buy mum's medicine Friday." | Unsure it split both correctly | Show both items separately, numbered |
| 3 | Corrects one word | Control | "Change" opens a minimal edit | If editing is a form, they quit | Natural-language edit: "no, Friday at 10" |
| 4 | Confirms | Trust | "Done. Two things saved." | None | Ask whether to notify someone in the nest |

**Success criterion:** 80% of audio messages resolve in a single exchange (no correction).
**What can go wrong:** noisy audio, two languages mixed, vague time ("in the afternoon").

---

## J3 ★ Agenda clash

**Trigger:** asks to save something that overlaps with what they already have.

| Step | What they do | What they feel | What they see | Friction | Opportunity |
|---|---|---|---|---|---|
| 1 | "Meeting with Marko Thursday at 14" | Natural | "Heads up: you have the dentist Thursday at 14." | Surprise | Name the clashing event, not just the hour |
| 2 | Reads the options | Relief | "Move it to 16:00, keep both, or move the dentist?" | Too many options | Three buttons, one sentence |
| 3 | Picks "16:00" | Control | "Done, meeting 16:00. Dentist stays at 14:30." | None | Confirm the full end state |
| 4 | Notifies the nest | Calm | "I told Ana." | Unsure Ana saw it | Delivery confirmation, not send confirmation |

**Success criterion:** 90% of clashes resolve in one exchange.
**What can go wrong:** the system offers to move the wrong event.

---

## J4 ★ Reminder at a bad moment

**Trigger:** the alert arrives during a meeting or while driving.

| Step | What they do | What they feel | What they see | Friction | Opportunity |
|---|---|---|---|---|---|
| 1 | Feels the buzz | Annoyance | "In 1 hour: Luka's dentist. Bring the card." | Interrupts | Alert with useful context, not just the time |
| 2 | Taps "In 15 min" | Relief | "I'll remind you at 14:15." | None | One tap, nothing to open |
| 3 | Second alert arrives | Guilt | "Still pending: dentist 14:30." | Feels chased | At most one retry, and only if the user asked |
| 4 | Taps "Done" | Closure | "Done." | None | Log it for the weekly review |

**Success criterion:** 70% of reminders resolve with one tap.
**What can go wrong:** the retry turns into spam and the user mutes the contact. A muted contact is a lost user.

---

## J5 ★ Family nest

**Trigger:** wants their partner to see the school calendar.

| Step | What they do | What they feel | What they see | Friction | Opportunity |
|---|---|---|---|---|---|
| 1 | "Create a nest with Ana" | Expectation | "Done. Send her this link." | Unsure Ana has to install something | State it: "She doesn't need to install anything" |
| 2 | Ana opens the link | Curiosity | Chat with Slavuj, nest already created | Distrust | Show who else is in and what they see |
| 3 | Ana adds an event | Collaboration | "Added to Family nest: parent meeting, Tuesday 18:00." | Unsure it clashes with Marija's stuff | Cross-user clash detection |
| 4 | Marija gets the alert | Control | "Ana added: parent meeting, Tuesday 18:00." | Notification overload | Group it: one digest per day, not one per event |
| 5 | They review the week | Calm | "My week" panel with both agendas | None | Export to Google Calendar |

**Success criterion:** 30% of users invite someone within the first two weeks.
**What can go wrong:** the nest fills with noise and someone leaves. A per-nest mute mode is required.

---

## J6 ★ Quick lookup

**Trigger:** about to leave and cannot remember what is scheduled.

| Step | What they do | What they feel | What they see | Friction | Opportunity |
|---|---|---|---|---|---|
| 1 | "What do I have tomorrow?" | Rushed | "Tomorrow: 9:00 meeting, 14:30 dentist, 18:00 Luka's football." | None | Answer in a single bubble |
| 2 | "And Friday?" | Trust | Friday's list | Has to ask again | Remember the conversation context |
| 3 | Asks for one detail | Need | Address, time, who organized it | Information scattered | One place per event |

**Success criterion:** response in under 3 seconds, no date ambiguity.
**What can go wrong:** "tomorrow" miscalculated by timezone. That is the error that destroys trust fastest.

---

## J7 Upgrade to Pro

**Trigger:** hit the free plan limit (3 WhatsApp alerts per month or 2 people per nest).

| Step | What they do | What they feel | What they see | Friction | Opportunity |
|---|---|---|---|---|---|
| 1 | Gets the limit notice | Annoyance | "You've used your 3 WhatsApp alerts this month." | Feels punished | Explain what still works for free |
| 2 | Sees the plans | Evaluation | Free / Pro €4.99 / Family €9.99 | Cannot tell the difference | A 4-row table, not 12 |
| 3 | Pays | Distrust | Stripe, card or SEPA | Does not trust the bot | Link to a payment page, never card data in chat |
| 4 | Returns to the chat | Relief | "Done, you're Pro." | None | Immediate confirmation and email receipt |

**Success criterion:** free to paid conversion of 3% to 5% per month.
**What can go wrong:** asking for the card inside the chat. Never.

---

## J8 Cancellation and deletion (GDPR)

**Trigger:** wants to leave or wants their data erased.

| Step | What they do | What they feel | What they see | Friction | Opportunity |
|---|---|---|---|---|---|
| 1 | "Delete my account" | Decided | "Delete everything? This cannot be undone." | Afraid of losing data | Offer export first |
| 2 | Confirms | Relief | "Done. We delete your data within 30 days." | None | Confirmation email with the date |
| 3 | Gets the email | Reassured | Confirmation and what was deleted | None | GDPR compliance that builds trust |

**Success criterion:** 100% of requests executed within 30 days, with evidence.
**What can go wrong:** personal data left in logs or backups with no expiry policy.

---

## Summary and thresholds

| Journey | Critical stage | Metric | MVP threshold |
|---|---|---|---|
| J1 First time | First capture | Activation in session 1 | 60% |
| J2 Audio | Comprehension | Resolved in 1 exchange | 80% |
| J3 Clash | Resolution | Resolved in 1 exchange | 90% |
| J4 Reminder | Action | Resolved with 1 tap | 70% |
| J5 Nest | Invitation | Invites someone within 14 days | 30% |
| J6 Lookup | Latency | p95 response | < 3 s |
| J7 Upgrade | Conversion | Free to paid, monthly | 3% to 5% |
| J8 Cancellation | Compliance | Deletion within deadline | 100% |

---

## States that must be designed (they are not edge cases)

- **Empty:** first time, no events, no nests.
- **Audio error:** noise, mixed languages, audio over 60 seconds.
- **Ambiguity:** "Thursday" said on a Thursday, "in the afternoon", "the 5th".
- **Duplicate:** the same event captured twice.
- **Out of hours:** a reminder at 3 am.
- **Channel down:** Viber not responding, WhatsApp rejecting the message.
- **User on two channels:** same number on WhatsApp and Telegram.
- **Nest conflict:** two people editing the same event.
