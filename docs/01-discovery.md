# 01 · Problem, users and competition

**Project:** Slavuj (personal and family agenda over chat)
**Status:** desk research, December 2026. No primary interviews yet (see §9).
**Scope:** defines the problem, the users and the competitive map that justify the MVP.

---

## 1. The category problem

People do not forget because they lack apps. They forget because writing things down costs more than remembering.

A concrete case: dentist on Thursday at 14:30. To keep that from slipping, today you have to open the calendar, create the event, set an alarm, tell your partner, and remember to bring the card. Four tools, two people, one brain.

Three friction points repeat across every product in the category:

1. **Capture.** The moment of writing it down is the most expensive one: unlock, open app, pick a date, save.
2. **Trust.** The user does not know whether the system understood. Did it save the 14th or the 4th?
3. **Sharing.** The agenda belongs to the family, but the tool belongs to one person.

Every product attacks one of the three. Almost none attacks all three at once. That is Slavuj's opening.

---

## 2. What problem each app solves

Prices checked in December 2026 on each vendor's site. They can change.

| Product | Problem it solves | How | Who it is for | Price | Weak spot |
|---|---|---|---|---|---|
| **Slavuj** (proposal) | The family does not forget, with nothing to install | Capture by audio or text in the chat you already use, confirm what was understood, remind and share through nests | Families and professionals in the Balkans and Europe | Free / €4.99 / €9.99 | New product, no users, depends on third-party channels |
| **Tero** (AR) | Personal and family agenda over WhatsApp | Audio, nests, morning brief, medication | 45+, mothers, Argentine families | Free / ARS 14,990 | WhatsApp only, LatAm only, payments outside the EU |
| **Mindie** | Reminders, notes, lists and calendar in one chat | WhatsApp and Telegram, 5 languages, audio and photos | Professionals who live in chat | $9/mo or $90/yr | Reminds only you, cannot edit events, no shared space |
| **NagMeLater** | The reminder keeps nagging until you act | Repeats every 30 min, habits, groups by code | Procrastinators | $4.99/mo or $99 lifetime | Read-only calendar, little AI |
| **Coco** | Edit the calendar from chat | Create, edit and view Google or Outlook events, 100+ languages | Google/Outlook users | $4 to $12/mo | No family focus, limited memory |
| **Memorae** | Be the "memory layer" above everything else | Multi-channel, long-term memory, teams, integrations | Teams and power users | Plans priced in "energy" | Opaque pricing, complexity |
| **Notis** | An "AI intern" that executes tasks | WhatsApp, email, iMessage, Slack, desktop | Founders and operators | $20 to $59/mo | Expensive, work-oriented, not family |
| **Motion** | Plan projects and calendar automatically | Auto-scheduling, priorities, teams | Teams and professionals | $19 to $69/mo | Desktop, expensive, no chat |
| **Reclaim** | Protect focus and habits inside the calendar | Automatic blocks, habits, buffers | Professionals with full calendars | Free / $10 to $18/mo | No chat capture, not family |
| **Todoist / Any.do** | Manage tasks everywhere | App plus WhatsApp bot (Any.do on premium) | Productivity users | $4 to $5/mo | Family coordination is not their job |
| **Google Calendar / Apple Reminders** | Capture and remind | Native, free, reliable | Everyone | Free | Slow capture, cannot parse complex sentences, no sharing across ecosystems |

**Reading the map.** The category splits in two:

- **Chat-first** (Tero, Mindie, Coco, Slavuj): win on capture, lose on depth.
- **Suites** (Motion, Reclaim, Todoist): win on depth, lose on capture.

The gap is chat-first with enough depth: editable calendar, shared agenda and explicit trust. None of the products reviewed combines all three.

---

## 3. Slavuj positioning

**Line:** your family's agenda, in the chat you already use.

Three decisions that define the product:

1. **Multi-channel by design.** Viber first in the Balkans, WhatsApp in Western Europe, Telegram as the cheap fallback channel.
2. **Nests as the unit of value.** The product is not "my reminders", it is "what happens to all of us".
3. **Visible trust.** Every capture is confirmed with what the system understood and corrected by replying, without menus.

**What Slavuj is not:** a project manager, an "AI intern", a habit tracker or a general-purpose chatbot.

---

## 4. Segments

| Segment | Where | Weight | Main pain | Channel | Expected spend |
|---|---|---|---|---|---|
| A. Families with school-age kids (30-45) | Balkans, Southern Europe | High | Daily coordination: school, appointments, activities | Viber / WhatsApp | €5 to €10/mo |
| B. Professionals who live in chat (25-40) | Western Europe | High | Last-minute changes, meetings, forgetting | WhatsApp | €5 to €10/mo |
| C. Over 45 with a "glorious memory" | Both | Medium | Everyday forgetting, medication | WhatsApp / Viber | €3 to €6/mo |
| D. Caregivers of elderly parents (40-60) | Balkans (emigration and grandparents) | Medium | Medical appointments, medication, coordinating with siblings | Viber | €5 to €10/mo |
| E. Groups and clubs (coaches, class reps) | Balkans | Low per account, high per user | Informing 20 to 50 people without a chaotic group chat | Viber | €15 to €30/mo |

**Launch priority:** A and D in the Balkans (Viber), B in Western Europe (WhatsApp).

---

## 5. Personas

### Marija, 38, Belgrade

- Admin worker, two kids (9 and 13), husband travels three days a week.
- Lives in Viber: school group, building group, family group.
- Her day: Luka's dentist appointment, parent meeting, her mother's medication.
- **Says:** "I don't need another app. I need someone to tell me on time."
- **Blocked by:** another password, another app, another place to check.
- **Wins if:** Slavuj replies in Viber with what it understood and tells her husband without her forwarding anything.
- **Success:** 3 reminders in the first week and 1 shared nest.

### Luca, 31, Milan

- Product designer, lives alone, dense calendar, changes plans constantly.
- Uses WhatsApp all day and Google Calendar badly.
- **Says:** "I write it down and then never look at it."
- **Blocked by:** paying $9/mo for something his phone already does.
- **Wins if:** captures by audio in 5 seconds and gets a morning brief he actually reads.
- **Success:** opens the brief 4 out of 7 days.

### Gordana, 52, Niš

- Cares for her mother (78) and works half shifts.
- Keeps medication on paper and in her head.
- **Says:** "I don't forget. I forget when there is too much."
- **Blocked by:** technology that has to be configured.
- **Wins if:** she speaks, Slavuj confirms the medicine and the time, and tells her brother.
- **Success:** zero missed doses in a month (self-reported).

---

## 6. Jobs to be done

- When I have my phone in hand and remember something, I want to note it in 5 seconds so I do not lose it.
- When someone in my family organizes something, I want everyone else to know so I do not repeat the information.
- When I have two things at the same time, I want to be warned before it becomes a problem.
- When the reminder arrives, I want to resolve it with one tap so I can go back to what I was doing.
- When I do not know what I have tomorrow, I want to ask in one sentence instead of opening three apps.

---

## 7. Competitive matrix

| Product | Channel | Audio | Editable calendar | Shared | Explicit GDPR / EU | Languages | Price |
|---|---|---|---|---|---|---|---|
| Slavuj (plan) | Viber, WhatsApp, Telegram | Yes | Google, Outlook, Apple | Nests with roles | Yes, EU data residency | 6+ | €4.99 / €9.99 |
| Tero | WhatsApp | Yes | "Coming soon" | Nests | No | Spanish | ARS 14,990 |
| Mindie | WhatsApp, Telegram | Yes | Add, list, delete | No | Not stated | 5 | $9/mo |
| Coco | WhatsApp, Telegram | Yes | Yes, edits | No | Not stated | 100+ | $4 to $12 |
| NagMeLater | WhatsApp | Partial | Read-only | Groups | Not stated | English | $4.99 |
| Memorae | 5 channels | Yes | Multi-calendar | Teams | Not stated | Several | Energy units |
| Notis | 5 channels | Yes | Yes | Teams | Not stated | English | $20 to $59 |
| Motion | Web, mobile | No | Yes, automatic | Teams | Partial | English | $19 to $69 |
| Reclaim | Web, mobile | No | Yes, automatic | Teams | Partial | English | $10 to $18 |
| Google / Apple | Native | Partial | Yes | Limited | Yes | All | Free |

---

## 8. Gaps and risks

**Open gaps**

1. **Viber.** None of the chat-first products reviewed is Viber-first. In Serbia, Bulgaria and Greece that is roughly 90% of the market.
2. **Real shared agenda.** Mindie and NagMeLater can remind friends, but there is no shared space with roles. Tero has nests and is not in Europe.
3. **Trust.** Almost none shows "this is what I understood" before saving.
4. **Compliance.** None advertises EU data residency or AI Act readiness. For a product that touches family health, that sells.

**Risks**

| Risk | Impact | Mitigation |
|---|---|---|
| Low price anchor (Coco $4, NagMeLater $4.99) | High | Justify price with family and nests, not with reminders. Entry tier at €4.99. |
| WhatsApp changes bot rules | High | Multi-channel from day one. Telegram as technical fallback. |
| Fast copy of the loop | Medium | The moat is local distribution (Viber, languages, community), not technology. |
| Health data (medication) | High | Explicit consent, DPO, EU residency, medical disclaimer. |

---

## 9. Evidence and limits

**What we know**

- Full teardown of Tero's site (10 pages): features, pricing, stack, privacy.
- 6 public reviews from Tero users on X, with explicit pain: memory after 45, "too much in my head".
- 11 products compared with public pricing: Mindie, NagMeLater, Coco, Memorae, Any.do, Hello Aria, Amiva, RecollyAI, Mobius, Yaya, Notis.
- Messaging penetration by country: Viber around 90% in the Balkans, WhatsApp around 80% in Europe.

**What we do not know (validate before building v1)**

- Whether a Balkan family pays €9.99/mo or the real ceiling is €4.99.
- Whether the nest gets used or stays as decoration.
- Whether audio is actually faster than typing in Serbian or Bulgarian (keyboards, Cyrillic/Latin transliteration).
- Whether people trust a Viber bot as much as a WhatsApp one.

**Validation plan (4 weeks)**

- 12 interviews: 4 per persona (Marija, Luca, Gordana).
- Proof of concept on Telegram with 20 real users, no marketing.
- Price test at three points: €4.99, €7.99 and €9.99, with a purchase-intent question and a real pre-sale.
