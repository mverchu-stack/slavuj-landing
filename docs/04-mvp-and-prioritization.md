# 04 · MVP and prioritization

**Project:** Slavuj
**Depends on:** 01 (problem, users), 02 (journeys)
**Goal:** decide what gets built first, what gets cut, and what number proves it worked.

---

## 1. What "MVP" means here

The MVP is not a smaller version of Tero. It is the smallest product that proves three things:

1. People will capture by chat, by audio, more than they type.
2. A shared nest changes behaviour (someone else acts on the agenda).
3. Someone pays €4.99 to keep it.

If any of the three fails, the product direction changes, and no amount of extra features fixes it.

**What the MVP is not:** a demo, a landing page with a waitlist, or a feature-complete assistant.

---

## 2. Hypotheses to validate

| # | Hypothesis | Signal that confirms it | Signal that kills it |
|---|---|---|---|
| H1 | Audio capture is faster and more natural than typing for our users | 50%+ of captures are audio after week 1 | Under 20% use audio |
| H2 | The family nest drives retention, not just convenience | Users with a nest have 2x D30 of users without | No difference in retention |
| H3 | €4.99 is acceptable in the Balkans | 3%+ free to paid, under 8% monthly churn | Under 1% conversion at 60 days |

---

## 3. Scope: v0 (validation, 3 weeks)

**Channel:** Telegram only.
**Why:** zero API cost, no approval queue, instant iteration. It validates the loop, not the market.

| Included | Why |
|---|---|
| Text and audio capture | Core interaction |
| Confirmation of what was understood | Core trust mechanic |
| One-off reminders with Done / Snooze | Core value |
| Morning brief (08:00, user timezone) | Habit loop |
| Clash detection | Differentiator |
| Personal agenda only | Keep the loop small |
| Basic telemetry | Needed for the gates |
| 20 invited users, no marketing | Cheap, honest signal |

**Explicitly excluded from v0:** payments, nests, calendar sync, web panel, multiple languages beyond English and Serbian.

**Exit criteria for v0**

- 20 users, 14 days.
- 60% activation in session 1.
- 80% of audio resolved in one exchange.
- 40% still active on day 7.
- At least 5 users say they would pay €4.99 (without being prompted with the price first).

---

## 4. Scope: v1 (commercial, 8 weeks)

**Channel:** Viber (Balkans) plus Telegram (fallback and cheap segment).

| Included | Why |
|---|---|
| Viber bot with rich buttons | The market is Viber-first |
| Nests with 2 to 5 people, owner and member roles | The reason to pay |
| Google Calendar read and write | Removes the "another silo" objection |
| Stripe checkout with SEPA and cards | No Mercado Pago in the EU |
| Free / Pro / Family plans | Monetization |
| English, Serbian, Bulgarian | Launch markets |
| Self-service deletion and export | GDPR |
| Quiet hours per user | Prevents churn from noise |
| Web panel "My week" (read-only) | Trust and control |

**Exit criteria for v1**

- 300 activated users in 60 days.
- D30 retention at or above 25%.
- Free to paid at or above 3%.
- On-time delivery at or above 99%.
- Cost per active user at or below 25% of ARPU.

---

## 5. Out of scope (and why)

| Feature | Why not now |
|---|---|
| Native iOS/Android app | The promise is "nothing to install". It contradicts the product. |
| WhatsApp at launch | Highest cost per message and policy risk. Comes in v1.1. |
| Outlook and Apple Calendar | Google covers 70%+ of the target; the rest is post-validation. |
| Voice replies (TTS) | Nice, not decisive. Costs latency and money. |
| Habits, streaks, goals | Turns the product into a habit tracker and dilutes the promise. |
| Expense splitting in nests | Real need, wrong moment. |
| B2B / clubs plan | High value per account but needs support and invoicing. v2. |
| Public API | No one is asking yet. |
| AI that "does everything" | Scope death. Slavuj does agenda, well. |

---

## 6. Prioritization (RICE)

**Formula:** (Reach × Impact × Confidence) / Effort.

- **Reach:** users affected per quarter, out of 1,000.
- **Impact:** 3 massive, 2 high, 1 medium, 0.5 low, 0.25 minimal.
- **Confidence:** 100% high, 80% medium, 50% low.
- **Effort:** person-weeks.

| # | Feature | Reach | Impact | Conf. | Effort | RICE | Decision |
|---|---|---|---|---|---|---|---|
| 1 | Instrumented onboarding (events, funnel) | 1000 | 3 | 90% | 1 | 2700 | Must |
| 2 | Self-service deletion and export | 1000 | 2 | 100% | 1 | 2000 | Must (legal) |
| 3 | Telegram channel | 1000 | 3 | 100% | 2 | 1500 | Must (v0) |
| 4 | Morning brief | 800 | 2 | 90% | 1 | 1440 | Must |
| 5 | Reminders with Done / Snooze | 900 | 3 | 95% | 2 | 1282 | Must |
| 6 | Audio and text capture | 1000 | 3 | 90% | 3 | 900 | Must |
| 7 | Quiet hours | 500 | 2 | 90% | 1 | 900 | Must |
| 8 | Localization (EN, SR, BG) | 900 | 3 | 90% | 3 | 810 | Must (v1) |
| 9 | Viber channel | 900 | 3 | 85% | 4 | 573 | Must (v1) |
| 10 | Clash detection | 600 | 2 | 80% | 2 | 480 | Should |
| 11 | Stripe payments | 300 | 3 | 90% | 2 | 405 | Must (v1) |
| 12 | Medication routines | 350 | 3 | 70% | 2 | 367 | Should |
| 13 | Google Calendar sync | 700 | 3 | 80% | 5 | 336 | Should (v1) |
| 14 | PWA push notifications | 600 | 2 | 70% | 3 | 280 | Could |
| 15 | ICS/JSON export | 150 | 2 | 90% | 1 | 270 | Should |
| 16 | Timezone and travel handling | 300 | 2 | 80% | 2 | 240 | Should |
| 17 | Nests (2 to 5 people) | 400 | 3 | 70% | 4 | 210 | Must (v1, strategic) |
| 18 | Web panel "My week" | 500 | 2 | 85% | 4 | 212 | Could (v1) |
| 19 | Shared lists | 300 | 2 | 70% | 2 | 210 | Could |
| 20 | Voice replies (TTS) | 200 | 2 | 60% | 2 | 120 | Won't (now) |

**Two notes on reading the table.**

- Compliance items (deletion, export) score high but are mandatory regardless of score. RICE does not decide legal obligations.
- Nests score low on RICE because reach is small early, yet they are the strategic bet (H2). Strategy overrides the score, and the risk is accepted explicitly.

---

## 7. MoSCoW

**Must (v0 + v1)**

Telegram, Viber, audio and text capture, confirmation, reminders with actions, morning brief, quiet hours, clash detection, nests with roles, Google Calendar, Stripe, localization EN/SR/BG, deletion and export, telemetry.

**Should**

Medication routines, ICS export, timezone handling, weekly summary, per-nest mute.

**Could**

Web panel, shared lists, PWA push, WhatsApp channel, Outlook.

**Won't (this cycle)**

TTS, habits, expenses, public API, B2B, native apps.

---

## 8. Release sequence

| Release | Content | Duration | Gate |
|---|---|---|---|
| v0.1 | Telegram, capture, confirm, reminders, brief | 2 weeks | Internal, 5 testers |
| v0.2 | Clash detection, telemetry, quiet hours | 1 week | 20 users, 14 days |
| v1.0 | Viber, nests, Google Calendar, Stripe, 3 languages | 6 weeks | Private beta, 50 users |
| v1.1 | WhatsApp channel, PWA push, weekly summary | 4 weeks | Public launch, Balkans |
| v1.2 | Outlook, shared lists, panel improvements | 4 weeks | Expansion, Western Europe |

---

## 9. Metrics and decision gates

**North star:** weekly active users who receive at least one reminder and act on it.

| Metric | Definition | Target v1 |
|---|---|---|
| Activation | First reminder created in session 1 | 60% |
| D7 retention | Active on day 7 after signup | 45% |
| D30 retention | Active on day 30 | 25% |
| Audio share | Captures by audio / total captures | 50% |
| Comprehension | Audio resolved in one exchange | 80% |
| Delivery | Reminders sent within 60 s of target | 99% |
| Nest adoption | Users with at least one nest | 30% |
| Conversion | Free to paid, monthly | 3% |
| Churn | Paid cancellations, monthly | < 8% |
| Cost per user | Infra + channel + LLM per active user | < 25% of ARPU |

**Decision rules**

- If activation is under 40% after 50 users, stop and fix onboarding before building anything else.
- If nests show no retention difference at 90 days, cut the feature and reposition around personal agenda.
- If conversion is under 1% at 60 days, the price or the paywall is wrong, not the product.

---

## 10. Unit economics (working assumptions)

Assumptions: 60 bot messages per user per month, LLM cost of $0.05 to $0.20 per user per month, one shared bot per channel.

| Channel | Fixed cost | Proactive message cost | Monthly cost at 60 messages | Note |
|---|---|---|---|---|
| Telegram | $0 | $0 | $0.05 to $0.20 (LLM only) | Best margin, worst reach in the Balkans |
| Viber | €100 to €115 per bot | €0.01 to €0.02 | €0.65 to €1.40 plus fixed | User-initiated sessions are free |
| WhatsApp | $0 | $0.03 to $0.06 utility | $1.80 to $3.80 | Margin collapses with frequent reminders |

**Consequence:** proactive reminders on WhatsApp can cost more than a €4.99 subscription if sent one by one. The design answer is to batch the morning brief and use PWA push for non-critical alerts, keeping WhatsApp for interactive messages.

**Break-even example:** 100 Pro users at €4.99 on Viber generate €499. Channel fixed cost is €115, LLM is about €15, infrastructure about €40. Gross margin is roughly 65% before support and payment fees.

---

## 11. MVP risks

| Risk | Early signal | Response |
|---|---|---|
| Audio comprehension in Serbian is poor | Under 60% resolved in one exchange | Fallback to text, improve prompts, add confirmation step |
| Viber approval or costs block launch | Delay over 3 weeks | Launch Telegram-first and use Viber for the paid tier |
| Nests create noise | Users muting the bot | Per-nest mute and daily digest |
| Stripe friction in the Balkans | Cart abandonment over 70% | Add local payment methods and annual plan |
| Support load per user is high | Over 10 minutes per user per month | Better self-serve answers, reduce free tier scope |
