# UX audits

Two audits of Slavuj, both dated 3 December 2026, before launch.

| Audit | What it covers | Read |
|---|---|---|
| Landing page | The live page at [mverchu-stack.github.io/slavuj-landing](https://mverchu-stack.github.io/slavuj-landing/), English and Spanish, desktop and mobile | [report.html](2026-12-03-landing/report.html) for stakeholders, [findings.md](2026-12-03-landing/findings.md) for the full record |
| First-run chat flow | Screens S1 to S8 in `docs/03-wireframes.html`, checked against the journeys and the MVP scope | [findings.md](2026-12-03-product-flows/findings.md) |

## Status of the fixes

The landing fixes from this audit shipped on 4 December 2026: waitlist calls to action, testimonials removed, dead footer links removed, channel and scope claims corrected, images compressed to WebP, and Open Graph and favicon added. The findings below describe the site as it was audited on 3 December 2026, not the current page.

## The short version

The landing page looks finished and cannot take a signup. Every "Start for free" opens WhatsApp's share screen with no recipient, the testimonials claim users of a product that does not exist, and four footer links return 404. Behind those, "Plans" opens a features list, no price appears anywhere, and the page promises channels and panel features the MVP will not ship. The first mobile view downloads 4.1 MB.

The chat flow has the right shape and three structural gaps: it saves a capture before the user confirms it, it offers no edit or delete for a saved event, and it designs no error states for the core audio input. The paywall also removes the channel the user chose, and the settings that the MVP marks as Must (quiet hours, language, channel, deletion) have no screen.

## How the audits were done

The ux-audit skill pipeline: framing, inventory, evidence, seven-step review, findings, curated report. Evidence came from the live URL at 1440x900 and 390x844, the DOM and CSS, Resource Timing on fresh loads, the repository source, and the product documents in `docs/`. No analytics, user testing or live bot was available, so behavioural claims are marked as hypotheses where they appear.

Every finding in the landing report is high confidence and was verified on the live page, in the DOM or in a measured load. Findings that depend on something the evidence cannot show stay in `findings.md` and are not developed in the report.

## Files

```
2026-12-03-landing/
  findings.md          full record: heuristic walk, craft check, 10 findings, evidence log
  report.html          curated report, English, self-contained (images as data URIs)
  input/               raw screenshots at 1440 and 390 px
  report-assets/       compressed screenshots used by report.html
2026-12-03-product-flows/
  findings.md          full record: heuristic walk, 10 findings, evidence log
  input/               screen captures of S1, S2, S4, S5, S7, S8
```

## Viewing the report

`report.html` is standalone: open it in a browser, no server or network needed. To serve the folder instead:

```bash
cd audits/2026-12-03-landing
python -m http.server 8123
```

Then open `http://127.0.0.1:8123/report.html`.

## Scope notes

- The Spanish page mirrors the English one, so the landing findings apply to both. Prices, legal pages and link previews are missing in both.
- The wireframes are low fidelity by design. The flow audit judges structure and copy, not visual craft.
- The audit does not test the bot, because no bot is live. It also does not replace a legal review of the privacy policy, terms or the medical disclaimer.
