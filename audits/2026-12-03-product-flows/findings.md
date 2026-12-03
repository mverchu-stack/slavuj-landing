# Audit: Slavuj first-run chat flow

**Date:** 2026-12-03
**Source:** `docs/03-wireframes.html` (S1 to S8), `docs/02-user-journeys.md`, `docs/04-mvp-and-prioritization.md`; screen captures in `input/`.
**Framing:** `other` — first-run chat flow and paywall, no playbook (the flow mixes onboarding, reminders and a trial paywall) — first use, from first contact to a shared nest — desired action: capture the first reminder and act on it when it fires.
**Profile applied:** no profile.

---

## Step 5 — Heuristic walk

| # | Heuristic | Result | Note |
|---|---|---|---|
| 1 | Visibility of system status | Pass | Every message shows what was heard and saved; the problem is when it saves (finding 1), not whether it reports. |
| 2 | Match between system and real world | Fail — see finding 6 | The morning brief promises weather and recall of a note from a month ago, neither in the MVP. |
| 3 | User control and freedom | Fail — see findings 2 and 10 | No edit, undo or delete for a saved event; no cancel from a reminder. |
| 4 | Consistency and standards | Pass | One chat, one three-action pattern, plain language. |
| 5 | Error prevention | Fail — see finding 1 | The parse is saved before the user confirms it. |
| 6 | Recognition rather than recall | Pass | Quick replies, numbered items and examples do the work. |
| 7 | Flexibility and efficiency of use | Pass | Audio, one-tap actions, natural-language edits. |
| 8 | Aesthetic and minimalist design | Pass | Three actions maximum, no menus, no forms. |
| 9 | Help users recover from errors | Fail — see finding 3 | No error states are designed for the core input. |
| 10 | Help and documentation | Pass | The landing FAQ and the in-chat "How it works" cover the basics. |

---

## Step 5b — Craft check

| Area | Result | Note |
|---|---|---|
| All visual areas | Not applicable | The wireframes are deliberately low-fidelity and grayscale; visual craft is audited on the landing page. |

---

## Blockers

### 1. The capture is saved before the user confirms it

- **What I see:** in S2, after the audio, Slavuj sends "I heard two things: 1. Luka's dentist, Thursday 14:30; 2. Mum's medicine, Friday 10:00". The next bubble is "Both saved. Want me to tell someone in the Family nest?" There is no question between hearing and saving. `docs/02` J2 says the user corrects a word and then confirms; the wireframe skips that step.
- **Why it matters:** Heuristic **#5 Error prevention** and **#3 User control and freedom** (https://www.nngroup.com/articles/ten-usability-heuristics/). A comprehension error becomes a saved wrong reminder, and the user only finds out when it fires. The product's promise is trust; this design spends it on the first interaction.
- **Precedent:** no precedent in the KB.
- **What I'd do:** "I heard X and Y. Save both?" with **Save**, **Change**, **Cancel**. Save only after the tap or an explicit "yes". If the parse is high-confidence, keep the confirmation line and add a short undo window instead of saving silently.
- **How to measure:** share of captures corrected before save; wrong-event rate; time from audio to saved.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — the wireframe and the journey contradict each other in writing.

### 2. No edit, undo or delete for an event already saved

- **What I see:** S2 offers "Change one" only on the fresh capture. No screen or message offers edit or delete for a saved event. S6 is read-only; S4 offers "Reschedule" only when a reminder fires. The "Not designed yet" list does not include edit or delete.
- **Why it matters:** signal `key-feature-without-visible-entry-point` → **Discoverability** (`kb/principles/discoverability.md` — Norman, *The Design of Everyday Things*, ch. 1). If the action leaves no visible trace, it does not exist for the user. A wrong event then requires support, and a product that cannot be corrected in the chat is not trusted with the family agenda.
- **Precedent:** no precedent in the KB.
- **What I'd do:** any saved event can be edited by replying in natural language ("move the dentist to 15:30", "delete the dentist"), with a confirmation for delete and a 10-minute undo. Add an **Edit** action to the reminder message. Keep the same language, never a form.
- **How to measure:** edits per 100 events; support requests per 100 users; delete confirmations completed.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — absence verified across S1 to S8 and the "not designed" list.

### 3. No error states are designed for the core input

- **What I see:** the "Not designed yet" list in `docs/03` includes "Error states: unintelligible audio, channel down, duplicate event." The MVP's core input is audio (`docs/04` §3), and the landing promises Viber, WhatsApp and Telegram. There is no error copy and no recovery action in any screen.
- **Why it matters:** Heuristic **#9 Help users recover from errors** (https://www.nngroup.com/articles/ten-usability-heuristics/). Noisy audio, a mixed language, a dropped channel and a duplicate are normal in a chat product, not edge cases. Without a designed recovery, the user repeats, fails again and leaves.
- **Precedent:** no precedent in the KB.
- **What I'd do:** design six messages with one recovery action each: unintelligible audio ("I couldn't hear that. Try again or type it."), channel down ("I can't reply on Viber right now. Your events are safe; try again in a few minutes."), duplicate ("This looks like the dentist you already have on Thursday. Save anyway?"), ambiguous time ("This Thursday or next?"), out-of-hours ("It's 3 am. I'll remind you at 8."), audio too long ("Send up to 60 seconds, or type it.").
- **How to measure:** recovery rate after an error; abandonment after an error; repeat attempts per failed audio.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — the gap is stated in the design document itself.

---

## High impact

### 4. The paywall removes the channel the user chose

- **What I see:** S8: "You've used your 3 free WhatsApp alerts this month. Your reminders still work on Telegram. Pro adds WhatsApp and unlimited alerts."
- **Why it matters:** signal `copy-emphasizes-what-you-lose` → **Loss Aversion** (`kb/principles/loss-aversion.md` — https://growth.design/psychology). The free tier takes away the channel the user chose and frames the alternative as a downgrade; it also contradicts the landing promise "the chat you already use". A user who is told to move to Telegram at the moment of payment is being punished for the behaviour the product wants.
- **Precedent:** no precedent in the KB.
- **What I'd do:** cap the number of proactive alerts, not the channel. Keep the user's channel on every plan; sell volume, nests and family members. If a channel has a hard cost, show the cost and offer a cheaper channel as an option, never as a penalty.
- **How to measure:** conversion at the first paywall; churn in the first paid month; channel switch rate after the paywall.
- **Ethics:** 🟡 manipulative — loss framing plus a forced channel change.
- **Confidence:** high — the copy is explicit.

### 5. Plan limits use three different units and do not compose

- **What I see:** S8: Free "3 alerts, 2 people per nest"; Pro €4.99 "unlimited, 1 nest"; Family €9.99 "5 people, unlimited nests". The units change between rows (alerts, people, nests); Free does not say how many nests, Pro does not say how many people. A couple with two people and two nests cannot tell which plan they need.
- **Why it matters:** signal `price-comparison-requires-mental-math` → **Cognitive Load** (`kb/principles/cognitive-load.md` — https://growth.design/psychology). Comparing plans in different units forces arithmetic and guesswork, which suppresses conversion at the exact moment the user is deciding.
- **Precedent:** no precedent in the KB.
- **What I'd do:** use the same rows for every plan: price, people, nests, proactive alerts, channels. Add a "best for" line per plan and mark one as recommended. Example: Free (1 person, 1 nest, 30 alerts), Pro (2 people, 1 nest, unlimited), Family (5 people, unlimited nests, unlimited).
- **How to measure:** time to choose a plan; conversion; support questions about limits.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — the table is explicit.

### 6. The morning brief promises weather and memory recall outside the MVP

- **What I see:** S5 includes "12°, rain in the afternoon. Take the umbrella." and answers "What do I need for the dentist?" with "The insurance card. It's in the note you saved on 12 November." Weather and long-term note retrieval are not in the MVP (`docs/04` §5 excludes weather; v0/v1 has no memory search). The wireframe's own "What to test" asks whether the weather line is useful or clutter.
- **Why it matters:** Heuristic **#2 Match between system and real world**. The brief promises capabilities the system will not have, so the first real brief feels poorer than the design that sold it.
- **Precedent:** no precedent in the KB.
- **What I'd do:** cut both from v1. The brief should contain today's events, the next one and one question prompt ("What do you need for the dentist?"). Add weather later only if users ask for it.
- **How to measure:** brief read rate (4 of 7 days), reply rate, feature requests for weather.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — wireframe against the MVP scope.

### 7. Quiet hours, language, channel and deletion have no screen

- **What I see:** `docs/04` §7 lists quiet hours, localization and channel preference as Must; `docs/03` "Not designed yet" lists "Settings: quiet hours, language, channel preference" and "Export flow and deletion confirmation". There is no screen or message to change any of them.
- **Why it matters:** signal `key-feature-without-visible-entry-point` → **Discoverability** (Norman, ch. 1). A Must-have with no entry point is a feature that does not exist for the user. Without quiet hours, a 3 am reminder gets the bot muted; a muted contact is a lost user. Deletion and export are also legal obligations (GDPR Art. 17 and 20).
- **Precedent:** no precedent in the KB.
- **What I'd do:** one Settings message reachable by typing "settings" or tapping the menu: quiet hours (start/end), language, channel, timezone, export, delete account. Four rows plus a danger zone, one screen. Deletion needs two confirmations and an email receipt.
- **How to measure:** share of users who set quiet hours; mute rate; night messages sent; deletion requests completed within 30 days.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — both documents state the gap.

### 8. The invited person's first screen is undesigned

- **What I see:** S7 ends with "Ana joined. She can see the shared events and add new ones." There is no screen for Ana's first contact. `docs/03` "Not designed yet" includes "Onboarding for the invited person, who arrives with no context."
- **Why it matters:** signal `empty-home-screen-without-first-action` → **Gulf of Execution** (`kb/principles/gulf-of-execution.md` — Norman, ch. 2). Ana opens an empty chat with no idea what the nest is, who else is in it, or what to do first. The invite is the growth loop, and it ends at the hardest moment.
- **Precedent:** no precedent in the KB.
- **What I'd do:** Ana's first message: "Ana, you're in the Family nest with Marija. You'll see the shared events and can add your own. Try: 'dentist Thursday at 9'." Show the next shared event and a **View the nest** button. Keep it to one screen and one action.
- **How to measure:** invite acceptance; first action by the invited person within 24 hours; nest retention at 14 days.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — the gap is stated in the design document.

---

## Polish

### 9. The nest invite is a raw URL

- **What I see:** S7 shows "viber.me/slavuj/n/fam-8f2a" as a chat bubble, plus a "Share link" button.
- **Why it matters:** Heuristic **#4 Consistency and standards**: a long technical URL is harder to trust and may wrap or truncate. The channel already has a native share sheet.
- **Precedent:** no precedent in the KB.
- **What I'd do:** use the channel's native share/invite action and keep a short code as a fallback. Show who the link is for before sending.
- **How to measure:** invite completion; share-to-join rate.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — visible in S7.

### 10. The reminder has no cancel action

- **What I see:** S4 offers Done / In 15 min / Reschedule. If the event is cancelled, there is no way to cancel it from the reminder; the user has to type.
- **Why it matters:** Heuristic **#3 User control and freedom**: the user can postpone or move, but not cancel, so a reminder that no longer applies keeps coming back.
- **Precedent:** no precedent in the KB.
- **What I'd do:** keep three actions and make the third **More**, with Cancel inside; or use Done / Snooze / Cancel and move Reschedule to the event.
- **How to measure:** one-tap resolution rate; mute rate.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — visible in S4.

---

## Observations with no match in the KB

- **S6 is read-only.** The panel has no edit affordance; that is consistent with the v1 scope, but the landing promises day, week and month views. Align the two.
- **Roles are invisible.** S7 says roles stay invisible until a conflict. The invited person still needs to know what they can do; the first message should say it in one line.
- **The wireframe text is schematic.** S6's 8 px labels are a drawing convention, not a real size; do not treat them as a design decision.

---

## Evidence log

- Wireframes: `docs/03-wireframes.html` S1 to S8.
- Journey contradiction: `docs/02-user-journeys.md` J2 steps 3 and 4.
- Scope: `docs/04-mvp-and-prioritization.md` §3, §5, §7.
- Self-declared gaps: `docs/03-wireframes.html`, "Not designed yet" list (settings, error states, invited-person onboarding, export and deletion).
- Paywall copy and plan table: S8.
- Brief copy: S5.
- Nest invite: S7.
