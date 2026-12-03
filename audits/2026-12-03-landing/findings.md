# Audit: Slavuj landing page

**Date:** 2026-12-03
**Source:** live URL — https://mverchu-stack.github.io/slavuj-landing/ (desktop 1440×900, mobile 390×844) plus screenshots saved in `input/`.
**Framing:** landing page (`landing-page`, playbook: `landing-page`) — first visit, acquisition — desired action: start a chat with Slavuj ("Start for free").
**Profile applied:** no profile.

---

## Step 5 — Heuristic walk

| # | Heuristic | Result | Note |
|---|---|---|---|
| 1 | Visibility of system status | Pass | Every section states what it is; the sticky nav marks position. The failure is the destination of the CTA (finding 1), not missing status. |
| 2 | Match between system and real world | Fail — see findings 1 and 6 | "Start for free" opens a share sheet, and the page describes a product with three live channels and features the MVP does not include. |
| 3 | User control and freedom | Pass | No forced flow, no signup, no modal. The user can leave at any point. |
| 4 | Consistency and standards | Fail — see finding 3 | Four footer links open 404 pages; a link must open what its label names. |
| 5 | Error prevention | Not applicable — no form, no input | The page asks for nothing, so there is nothing to validate. |
| 6 | Recognition rather than recall | Pass | The hero shows a real chat, the features name concrete situations, the FAQ answers the obvious objections. |
| 7 | Flexibility and efficiency of use | Pass | One primary action, one secondary; anchors let people jump. |
| 8 | Aesthetic and minimalist design | Fail — see finding 10 | Product screenshots are cropped mid-word, which reads as a broken asset. |
| 9 | Help users recover from errors | Fail — see finding 3 | The 404 page is GitHub's default, with no way back to Slavuj. |
| 10 | Help and documentation | Pass | The FAQ covers app, channels, medical disclaimer, price model and sharing. |

---

## Step 5b — Craft check

| Area | Result | Note |
|---|---|---|
| Typography | Match — see finding 9 | A tracked uppercase kicker sits above every section; the 12.8px blue kicker measures 3.68:1 on white, below AA. The type scale itself is consistent (Geist, 4 weights). |
| Color | Clean | Black, white and off-white with a single blue accent; no gradient except white overlays on the hero. |
| Layout | Match — see finding 9 | The page follows the default landing sequence (hero, two CTAs, screenshot, feature rows, testimonials, FAQ, CTA, footer) and repeats the same alternating row six times. |
| Motion | Clean | Subtle fade-up on scroll; `prefers-reduced-motion` disables it. |
| Surfaces | Clean | One radius family, consistent shadows, no border-plus-shadow mix. |
| Accessibility | Match — see findings 7 and 9 | Skip link, focus-visible, alt text and reduced motion are present; the menu toggle is 36×35 and the kickers fail contrast. |
| Writing | Match — see findings 2, 4 and 6 | The testimonials claim real users, "Plans" names a features section, and the FAQ names a plan that does not exist elsewhere. |
| Mobile | Match — see findings 5 and 7 | No horizontal overflow at 390px; the first view transfers 4.1 MB; tap targets under 40px. |
| Code | Match — see "Technical observations" | No Open Graph tags, no favicon, no width/height on images. |

---

## Blockers

### 1. The main action does not start Slavuj

- **What I see:** every "Start for free" (nav, hero, final CTA) points to `https://wa.me/?text=Hi%20Slavuj`. Opening it returns WhatsApp's "Share on WhatsApp" page with the text "Hi Slavuj" and no recipient. "Try on Telegram" points to `https://t.me/`, Telegram's home page. No phone number, bot username or Viber link appears anywhere on the page, although the hero says "Add Slavuj on WhatsApp, Viber or Telegram".
- **Why it matters:** Heuristic **#2 Match between system and real world** (https://www.nngroup.com/articles/ten-usability-heuristics/) plus **Gulf of Execution** (`kb/principles/gulf-of-execution.md` — Norman, *The Design of Everyday Things*, ch. 2). The label promises a start; the result is a share sheet. The visitor knows what they want and cannot execute it.
- **Precedent:** no precedent in the KB.
- **What I'd do:** give each channel one working destination: `wa.me/<number>` for WhatsApp, a Viber bot deep link, `t.me/<bot>` for Telegram. Keep one primary CTA and move the other channels to a small "also on" row. If the bot is not live yet, replace the CTAs with a waitlist and say so; do not ship a button that cannot work.
- **How to measure:** CTA clicks that result in an opened chat (not just a click); first messages sent / landing visitors.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — verified live (HTTP response and rendered page).

### 2. The testimonials claim real users who do not exist

- **What I see:** the section heading is "This is what people say about Slavuj." with the line "Real answers from people who started using it." Six quotes carry names and handles: Mariana (@Malva1989), Ameli Garcia (@melitagarciag), cяя (@Carlii91), Luis (@Luiskelly71), h julie (@petitejuliee), Gordo Grog (@GordoGrog). No Slavuj bot exists (finding 1), so nobody could have started using it; the owner confirmed the quotes were copied from another page. The cards also sit about three screens below the hero CTA, not next to the decision.
- **Why it matters:** craft anti-pattern `invented-people` (`kb/craft/antipatterns.md` — https://github.com/miqdadbadjuber/anti-slop): fabricated social proof makes an empty product look busy. **Social Proof** (`kb/principles/social-proof.md` — https://growth.design/psychology) only works when the proof is real and verifiable; anonymous or perfect quotes raise suspicion. Fake reviews are also a prohibited commercial practice in the EU (Unfair Commercial Practices Directive, Annex I, point 23b).
- **Precedent:** Arc (moment 1, applies): a verifiable outside review sits right above the download button, at the point where someone decides — https://growth.design/case-studies/social-proof (growth.design analysis, no published result).
- **What I'd do:** remove the section until there are real users who consented. Then quote two or three of them with a first name, a concrete context and the channel they used, and place them next to the CTA. If there are no users yet, replace the section with a founder note or a second product demo; an honest empty state beats invented proof.
- **How to measure:** CTA conversion with and without the section; complaints or reports about the quotes; legal review sign-off.
- **Ethics:** 🟡 manipulative — fabricated proof.
- **Confidence:** high — page copy plus owner confirmation; there is no live product to verify usage.

### 3. Terms, Privacy, Report a bug and My week open 404s

- **What I see:** the footer links to `/terminos/`, `/privacidad/`, `/reportar/` and `/panel/`; all four return 404 from GitHub Pages. The footer shows only "© 2026 Slavuj. Made with care." — no legal entity, address or contact beyond `hola@slavuj.app`.
- **Why it matters:** Heuristic **#4 Consistency and standards** (https://www.nngroup.com/articles/ten-usability-heuristics/): a link must open what its label names. Heuristic **#9 Help users recover from errors**: the 404 is GitHub's default page, with no route back. For an EU product that will store health-adjacent data, a missing privacy policy and terms is also a GDPR Art. 13 gap.
- **Precedent:** no precedent in the KB.
- **What I'd do:** publish the four pages before launch. If they are not ready, remove the links: a missing link is better than a 404. Add the legal entity and a contact address to the footer. Replace the default 404 with a branded page that links home.
- **How to measure:** 404 rate in analytics; support emails; legal review sign-off.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — verified live (HTTP 404 on all four).

---

## High impact

### 4. "Plans" opens a features section and the page never shows a price

- **What I see:** the nav and footer "Plans" link points to `#plans`; that section's heading is "FEATURES — Everything you need to stop forgetting things." and it contains six feature blocks. There is no € or $ anywhere on the page. The FAQ mentions a paid plan called "Slavuj+", a name that appears nowhere else; the wireframe paywall calls the plans Free / Pro €4.99 / Family €9.99.
- **Why it matters:** signal `message-names-nonexistent-section` → **System Image** (`kb/principles/system-image.md` — Norman, *The Design of Everyday Things*, ch. 1). The label says Plans, the destination is Features, and the plan name changes between the landing and the product. The visitor cannot form a model of the offer, and the page asks for trust without showing the cost.
- **Precedent:** no precedent in the KB (the case for this signal is onboarding, not a landing page).
- **What I'd do:** add a real pricing block under `#plans` with three plans, prices, limits and one recommended plan. Rename the features section `#features`. Use one naming system everywhere (Free / Pro / Family, or Free / Slavuj+). If pricing is not decided, label the nav "Features" and say "Pricing at launch" instead of hiding it.
- **How to measure:** clicks on "Plans" that reach a pricing view; time on the pricing block; conversion; support questions about price.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — live DOM and page text.

### 5. The first view transfers 4.1 MB of images

- **What I see:** at 390×844, a fresh load transfers 4,118 KB across 5 requests: `hero-mobile.png` 1,380 KB, `cta-bg.png` 1,504 KB and `chat.png` 1,228 KB. At 1440×900 it is 4,274 KB, with `hero-desktop.png` at 1,537 KB. The 15 assets in `landing/images` total 19.0 MB. All are PNG; there is no `srcset`, no `width`/`height`, and `cta-bg.png` is a CSS background on the last section, so it downloads on first paint even though it is three screens down.
- **Why it matters:** Heuristic **#1 Visibility of system status** (https://www.nngroup.com/articles/ten-usability-heuristics/) and the **Doherty Threshold** (`kb/principles/doherty-threshold.md` — https://lawsofux.com/doherty-threshold/): above 400 ms attention disengages. On a mobile connection in the Balkans, 4 MB is several seconds of blank or partial hero. The first view is also the LCP.
- **Precedent:** no precedent in the KB.
- **What I'd do:** export AVIF and WebP at two widths (mobile 720, desktop 1440) and use `<picture>` or `image-set()` for the hero; convert `cta-bg` to an `<img loading="lazy">` inside the section; add `width`/`height` or `aspect-ratio` to every image; preload only the LCP image; delete unused files (`avatar.png` is still in the folder). Target under 500 KB for the first view.
- **How to measure:** LCP at p75, total bytes on first load, mobile bounce rate.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — measured with Resource Timing on fresh mobile and desktop loads.

### 6. The page promises what the MVP will not ship

- **What I see:** the hero and FAQ say Slavuj is available on WhatsApp, Viber and Telegram; there is no bot on any of them (finding 1). The "My week" block promises "day, week and month views"; the MVP is a read-only weekly panel. It also promises "Shared lists: groceries, gifts, pending"; shared lists are a "Could" in the MVP, not v1. The morning-brief wireframe adds weather and recall of "the note you saved on 12 November", neither in the MVP scope. The paid plan is "Slavuj+" in the FAQ and Pro/Family in the paywall.
- **Why it matters:** Heuristic **#2 Match between system and real world**: the page's model of the product exceeds what will exist at launch. The first session then contradicts the page, which is the fastest way to lose a user who arrived with high expectations.
- **Precedent:** no precedent in the KB.
- **What I'd do:** ship the page with only what v1 has. Mark the rest "coming" with a date, or remove it. Align the plan names with the product. Keep the FAQ's medical disclaimer; it is honest and it belongs there.
- **How to measure:** support tickets that mention a missing feature; refund rate; week-1 NPS.
- **Ethics:** 🟢 legitimate (premature claims, not deceptive intent).
- **Confidence:** high — page text against `docs/04-mvp-and-prioritization.md` §5 and wireframe S5.

### 7. Tap targets on mobile are below 40px

- **What I see:** at 390×844 the menu toggle measures 36×35 px. Footer links are 18 px tall; nav menu items are 18 px tall with about 33 px between them. The primary CTA is 49 px tall and fine.
- **Why it matters:** signal `small-button-or-target` → **Fitts's Law** (`kb/principles/fitts-law.md` — https://lawsofux.com/fittss-law/): small targets raise the chance of a miss, and a missed menu tap is a visitor who never sees the sections.
- **Precedent:** no precedent in the KB (the only case is a checkout).
- **What I'd do:** make the toggle and every menu/footer link at least 44×44 px using padding, not a larger font. Keep the visual size; extend the hit area.
- **How to measure:** mobile menu open rate; tap errors from session recordings; accessibility audit.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — measured live at 390 px.

---

## Polish

### 8. The features section has seven H2s and no H3s

- **What I see:** `#plans` contains one H2 ("Everything you need to stop forgetting things.") plus six more H2s, one per feature. The page has no H3. Visually the hierarchy is clear; in the document outline every feature claims the same level as the section.
- **Why it matters:** Heuristic **#4 Consistency and standards** plus **Scanning, Not Reading** (`kb/principles/scanning-not-reading.md` — Krug, *Don't Make Me Think, Revisited*, ch. 2). A flat outline makes the page harder to scan and to navigate with a screen reader.
- **Precedent:** no precedent in the KB.
- **What I'd do:** one H2 for the section, one H3 per feature. Keep the visual size independent of the tag.
- **How to measure:** accessibility tree check; heading audit in Search Console.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — DOM.

### 9. Template tells, and the kickers fail contrast

- **What I see:** "HOW IT WORKS", "FEATURES", "WHAT PEOPLE SAY" and "FAQ" sit as tracked uppercase labels above every section. The page follows the default landing sequence (hero, subtitle, two CTAs, screenshot, feature rows, testimonials, FAQ, CTA, footer), and the six feature rows repeat the same alternating composition. The kickers are 12.8 px, weight 700, #3B82F6 on white: 3.68:1, below the 4.5:1 AA threshold for text that size.
- **Why it matters:** craft anti-patterns `kicker-above-heading`, `tracked-uppercase-section-labels` and `template-landing-sequence` (`kb/craft/antipatterns.md` — https://github.com/miqdadbadjuber/anti-slop). These are training defaults rather than decisions from the content; the kickers repeat what the headings already say, and the low-contrast blue makes them hard to read.
- **Precedent:** no precedent in the KB.
- **What I'd do:** delete the kickers (the headings already say it), or keep one functional label and darken it to #1D4ED8. Break the alternating rhythm once with a full-bleed demo or a two-column comparison. Consider merging "How it works" into the hero demo, since it repeats the same chat.
- **How to measure:** scroll depth and section engagement; qualitative review.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — visible in the DOM/CSS; the sequence is a judgment call.

### 10. The panel screenshot is cropped mid-word

- **What I see:** in the "Yours and your nests'" section, `panel.png` is cut at the card's right edge: "Pending tas", "Pay the electricit", "Nests summ". The chat mockups in the feature cards are also clipped at the card edge, though their text stays readable.
- **Why it matters:** Heuristic **#8 Aesthetic and minimalist design** (https://www.nngroup.com/articles/ten-usability-heuristics/): a cut word reads as a broken asset and undermines the demo's credibility, on a page whose job is to make the product look finished.
- **Precedent:** no precedent in the KB.
- **What I'd do:** use a version of the panel with the full labels, or crop at a clean boundary (between columns, not through a word). If the bleed is intentional, mask it with a fade and keep the words intact.
- **How to measure:** visual QA; no direct metric.
- **Ethics:** 🟢 legitimate.
- **Confidence:** high — visible in the live screenshot.

---

## Observations with no match in the KB

- **No link preview.** The page has no `og:title`, `og:description`, `og:image` or `twitter:card`, and no favicon. Shared in WhatsApp, Viber or Telegram, the link appears as a bare URL; every load also logs a 404 for `/favicon.ico`. For a product distributed through chat, the preview is the first impression. Add a 1200×630 OG image, the four OG/Twitter tags and a favicon set.
- **No legal identity.** The footer has no company name, address or VAT number. For an EU launch, add an imprint.
- **No analytics or consent.** There is no measurement of the funnel, and no consent banner. If analytics is added, it needs consent in the EU.
- **Unused asset.** `landing/images/avatar.png` (23 KB) is still in the folder but is not referenced by either page.

---

## Evidence log

- Live URL: `https://mverchu-stack.github.io/slavuj-landing/` (HTTP 200).
- Spanish page: `/index-es.html` (HTTP 200); it mirrors the same links and the same missing metadata.
- 404s: `/panel/`, `/terminos/`, `/privacidad/`, `/reportar/`, `/favicon.ico`.
- CTA destinations: `https://wa.me/?text=Hi%20Slavuj` (WhatsApp "Share on WhatsApp" page, no recipient), `https://t.me/` (Telegram home).
- Mobile first load at 390×844: 4,118 KB, 5 requests. Desktop at 1440×900: 4,274 KB, 5 requests.
- Images: 15 files, 19.0 MB total; 14 PNGs between 1.1 and 1.5 MB.
- Tap targets: toggle 36×35; footer links 18 px tall; primary CTA 137×49.
- Kicker: 12.8 px, 700, #3B82F6 on #FFFFFF = 3.68:1.
- Console: one error, `/favicon.ico` 404.
- No horizontal overflow at 390 px; `prefers-reduced-motion` handled; skip link and focus-visible present.
