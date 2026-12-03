# 05 · Accepting or rejecting development deliveries

**Project:** Slavuj
**Purpose:** make "done" objective. A delivery is accepted on evidence, not on a demo.
**Applies to:** every feature, every channel, every release.

---

## 1. Roles

| Role | Owns | Cannot do |
|---|---|---|
| Product (PO) | Scope, priority, final acceptance | Approve without running the acceptance tests |
| Development | Implementation, tests, documentation | Declare a feature done alone |
| QA | Test plan, regression, evidence | Change scope |
| UX | Flow, copy, states | Approve a flow that breaks the journey |

In a one-person team, the same person plays several roles, but the checks stay. Self-approval requires written evidence in the ticket.

---

## 2. Definition of Ready

A story enters development only if it has:

- A user story in the format "As a [persona], I want [action] so that [outcome]".
- Acceptance criteria in Given/When/Then, including at least one error case.
- The journey it belongs to (J1 to J8) and the screen or message where it happens.
- Copy in every launch language.
- Defined telemetry events.
- A stated channel (Telegram, Viber, WhatsApp) and whether it is channel-specific.
- No open dependency on an undecided design.

If any item is missing, the story goes back to refinement. It does not enter the sprint.

---

## 3. Acceptance criteria, by example

### Story 1: Audio capture

*As a Viber user, I want to send an audio and have Slavuj save the event, so I do not have to type.*

- **Given** an audio of up to 60 seconds in Serbian, **when** I send it, **then** within 8 seconds I receive a message with title, date and time.
- **Given** the audio says "Thursday at 14:30" and today is Tuesday, **when** it is processed, **then** the date is the Thursday of the same week.
- **Given** an unintelligible audio, **when** transcription fails, **then** Slavuj asks me to repeat and creates nothing.
- **Given** an event already exists at that time, **when** the new one is saved, **then** Slavuj offers to move it instead of creating a duplicate.
- **Given** an audio in a language other than the configured one, **when** it is processed, **then** Slavuj answers in the configured language and states which language it understood.

### Story 2: Reminder with actions

*As a user, I want to resolve a reminder with one tap, so I can keep doing what I was doing.*

- **Given** an event with a 60-minute reminder, **when** the time arrives, **then** exactly one message is sent with three actions: Done, In 15 min, Reschedule.
- **Given** I tap Done, **when** the action is processed, **then** the event is marked complete and no further reminder is sent.
- **Given** I tap In 15 min, **when** the action is processed, **then** exactly one new reminder is scheduled and the action is logged.
- **Given** I do not reply, **when** 24 hours pass, **then** Slavuj sends at most one follow-up and then stops.
- **Given** quiet hours are active, **when** a non-critical reminder is due, **then** it is held until the window ends.

### Story 3: Account deletion (GDPR)

*As a user, I want to delete my account and my data, so I can leave without leftovers.*

- **Given** I write "delete my account", **when** the request is received, **then** Slavuj asks for explicit confirmation in two steps.
- **Given** I confirm, **when** the request is processed, **then** all personal data is deleted within 30 days, including nests I own.
- **Given** the deletion completes, **then** I receive an email confirming the date and what was deleted.
- **Given** the deletion is requested, **then** no personal data remains in application logs.

---

## 4. Definition of Done

A feature is done only when all of these are true:

**Functional**
- Every acceptance criterion passes in the target channel.
- Error paths are implemented, not just the happy path: no audio, no network, duplicate message, expired session.
- Idempotency: the same inbound message processed twice does not create two events.

**Quality**
- Automated tests cover the critical acceptance criteria.
- Manual test on a real device with a real phone number, in every launch language.
- Regression suite passes on the other channels.

**Privacy and security**
- No phone numbers, names or message content in logs.
- Data retention applied per category.
- Deletion path tested end to end.

**Performance and cost**
- p95 response under 3 seconds for text, under 8 seconds for audio.
- Cost per interaction measured and reported.
- Rate limits and retries in place.

**Operability**
- Alerts exist for delivery failures and error spikes.
- The feature can be turned off without a deploy.
- Runbook updated with what to do when it breaks.

**Documentation**
- The story is updated with what was built and what was not.
- Copy is final in all languages.
- Telemetry events are documented and firing.

**Acceptance**
- PO ran the acceptance tests and recorded evidence.
- UAT with at least 3 users outside the team for user-facing flows.

---

## 5. QA matrix

| Dimension | What gets tested | Minimum |
|---|---|---|
| Functional | Every acceptance criterion | 100% |
| Channels | Telegram, Viber, WhatsApp | Every channel in the release |
| Languages | EN, SR, BG | Every language in the release |
| Input types | Text, audio, photo, PDF | Every type supported |
| Ambiguity | "Thursday", "the 5th", "in the afternoon", two events in one message | At least 10 cases |
| Time | Timezone change, DST, 23:59 to 00:01, reminder across midnight | At least 5 cases |
| Failure | No network, channel down, LLM timeout, duplicate webhook | Every failure path |
| Privacy | Logs, deletion, export | Every release |
| Accessibility | Text alternatives for buttons, no emoji-only meaning, contrast | Every new screen |
| Load | 100 concurrent captures | Before public launch |

---

## 6. UAT script

Five users per release, from the target personas, who have never seen the product.

**Rules:** no help, no leading questions, think aloud, record the screen.

| # | Task | Success looks like | Time budget |
|---|---|---|---|
| 1 | Create your first reminder | Created without asking for help | 90 s |
| 2 | Send an audio with two events | Both saved, correctly split | 60 s |
| 3 | Ask what you have tomorrow | Correct answer in one message | 15 s |
| 4 | Move an event that clashes | Resolved in one exchange | 45 s |
| 5 | Invite someone to your nest | Invitation sent and accepted | 2 min |
| 6 | Delete your account | Completed with confirmation | 2 min |

**Pass bar:** 4 of 5 users complete tasks 1 to 4 unaided. Task 5 passes if 3 of 5 complete it. Task 6 must pass for 5 of 5.

Every hesitation over 5 seconds is logged as an observation, even if the task succeeds.

---

## 7. Rejection protocol

### Severity levels

| Level | Definition | Examples | Release impact |
|---|---|---|---|
| **S1 Blocker** | Data loss, wrong recipient, wrong charge, full outage | Reminder sent to the wrong person, duplicate charge, events deleted | Blocks release |
| **S2 Major** | Core function broken in a channel or language | Audio fails in Serbian, Viber buttons do not respond | Blocks that channel or language |
| **S3 Minor** | Works with a workaround | Wrong date format, retry needed | Accepted with a ticket and a deadline |
| **S4 Cosmetic** | Visual or copy issue | Misaligned text, typo | Backlog |

### How a rejection is written

A rejection is valid only with:

1. The story and acceptance criterion that failed.
2. Reproduction steps, numbered.
3. Evidence: video, screenshot, log line or message ID.
4. Environment: channel, language, device, timezone.
5. Severity and expected behaviour.

"The audio does not work" is not a rejection. "In Viber, Serbian, Android 14, a 12-second audio saying 'Thursday at 14:30' returns 'I didn't understand' and creates nothing; message ID 8f2a; expected the dentist event" is.

### Response times

| Severity | First response | Fix | Re-test |
|---|---|---|---|
| S1 | 2 hours | 24 hours | Same day |
| S2 | 1 business day | 3 business days | 48 hours after fix |
| S3 | 3 business days | Next release | Next release |
| S4 | Next refinement | Backlog | Not required |

### Rules

- A fix reopens the story until the acceptance criterion passes again.
- Any change to a previously accepted feature requires a regression run of its journey.
- A delivery cannot be accepted with an open S1 or S2.
- Accepting with S3 requires a written deadline and a named owner.

---

## 8. Release gates

| Gate | Requirement | Evidence |
|---|---|---|
| Code | Reviewed, tests green | Pull request and CI run |
| Functional | All Must stories accepted | Acceptance sheet |
| Regression | Previous journeys pass | QA run |
| Privacy | No PII in logs, deletion tested | Log sample and test record |
| Performance | p95 within target | Load test report |
| Cost | Cost per user within budget | Dashboard screenshot |
| UAT | Pass bar met | Session recordings and notes |
| Rollback | Feature flag or revert plan ready | Runbook entry |

---

## 9. Acceptance sheet (template)

| # | Criterion | Expected | Observed | Evidence | Result |
|---|---|---|---|---|---|
| 1 | Audio saved under 8 s | Event created | Event created in 6.2 s | Video 00:42 | Accepted |
| 2 | Unintelligible audio | Asks to repeat | Asked to repeat | Message 9c1 | Accepted |
| 3 | Duplicate event | Offers to move | Created duplicate | Log 77ab | Rejected S2 |

**Decision:** accepted / accepted with conditions / rejected
**Conditions:** list of S3 items with owner and date
**Signed by:** PO, QA, Dev
**Date:**

---

## 10. Warning signs in a delivery

- The demo uses curated data that never appears in production.
- "We'll fix it after launch" on an S1 or S2.
- Metrics shown without a definition or a date range.
- No error states, only the happy path.
- Features nobody asked for, shipped to look productive.
- Tests that assert the mock, not the behaviour.
- Personal data visible in logs during the demo.
- A story closed without the acceptance criteria being re-read.
