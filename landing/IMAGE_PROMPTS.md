# Image prompts for the Slavuj landing page

> Generate with GPT Image 2 (or similar). Save each file in `landing/images/` with the indicated name.
> General style: clean, minimal, modern, matching the pepaiapp.com look. Palette: white (#ffffff), light gray (#f9fafb), blue tint (#e2eefb), text #111827, blue accent #3b82f6, purple #a855f7, pink #e879b0, green #22c55e, amber #f59e0b. Typography feel: Geist (clean, bold, tight tracking). Avoid AI-slop: no purple-to-blue gradients, no excessive glassmorphism, no sparkle/star/magic icons, no invented statistics, no fake testimonials.

---

## 1. Mascot — `mascot.png`
**Prompt:**
"A friendly, minimal nightingale (slavuj) bird character, small and approachable, with soft rounded shapes, expressive but not cartoonish. Colors: deep forest green body, warm amber beak and chest accent, cream belly. Flat illustration style with subtle shading, no harsh outlines, no neon, no glow. Plain white background. The bird should feel like a helpful companion, not a logo mascot. No text."

## 2. Hero — chat screenshot — `hero-chat.png`
**Prompt:**
"A realistic smartphone screen mockup showing a WhatsApp-style chat conversation with an assistant named 'Slavuj'. The chat shows: an audio message bubble (0:14 duration) sent by the user, then a reply from Slavuj listing 3 items: 'Thu 10:30 pediatrician for Juana', 'Fri authorization signed for school', 'Pay the electricity bill before the 15th', then a message 'Heads up: at 10 on Thursday you have the team daily. Move it to 12?' and a user reply 'Yes, move it'. Clean white chat background, blue accent for the assistant, no real phone brand, no status bar clutter. Aspect ratio 9:16, portrait."

## 3. Feature 1 — transcribed audio — `feature-audio.png`
**Prompt:**
"A smartphone screen showing a chat where a 0:22 audio message was transcribed by an assistant into a clean bulleted list: 'Friday 10:00, school play (wear white)', 'Tuesday 17:30, pediatrician', 'Saturday, Lola's birthday: I'll remind you about the gift on Thursday', 'Day 10, club fee due'. WhatsApp-style bubbles on white background, blue accent. No extra UI chrome. Aspect ratio 4:3."

## 4. Feature 2 — clash warning — `feature-clash.png`
**Prompt:**
"A smartphone chat screen showing a clash warning: a message bubble from the assistant saying 'Heads up: at 10 you have the team daily. Move it to 11?' with two quick-reply buttons 'Yes, move it' and 'No, leave it'. Clean, minimal, blue accent on white. Aspect ratio 4:3."

## 5. Feature 3 — medication reminder — `feature-reminder.png`
**Prompt:**
"A smartphone chat screen showing a medication reminder at 21:00: 'It's 21:00: take the pill.' with two buttons 'Done' and 'In 15 min', then a user reply 'Done', then assistant reply 'Nice one. Tomorrow at the same time I'll remind you again.' Calm, accessible, minimal. Aspect ratio 4:3."

## 6. "My week" panel — `panel-week.png`
**Prompt:**
"A clean web dashboard titled 'My week' showing a weekly calendar grid (Monday to Sunday) with colored event chips per nest (Family, Work, Personal), a sidebar with pending tasks (Pay the electricity bill, Reply to Lucia, Renew car insurance) with 'Done' buttons, and a nests summary. White background, blue and purple accents, Geist-style bold headings, clean sans-serif body. Desktop 16:9 aspect ratio. No fake data beyond plausible example events."

## 7. Shared nests (optional) — `nests.png`
**Prompt:**
"A simple illustration of three people (a couple and a child) each holding a phone, connected by a soft blue line to a shared calendar icon, representing a shared family agenda. Warm, minimal, flat style, blue and amber accents on white. No text. Aspect ratio 16:9."

## 8. Open Graph / social — `og-image.png`
**Prompt:**
"A social sharing card (1200x630) for 'Slavuj — Your agenda by chat'. Left side: the nightingale mascot and the headline 'Say it. Slavuj remembers.' in bold Geist-style sans-serif. Right side: a small phone mockup showing a chat. White background, blue and purple accents. No fake stats or numbers."

---

## Usage notes
- Replace the `.phone-placeholder` / `.feature-media` blocks in the HTML with `<img src="images/..." alt="..." loading="lazy">` once generated.
- Keep descriptive `alt` text (accessibility).
- Optimize to WebP if possible, keeping PNG as fallback.
- Do not invent statistics or testimonials: the reviews use real quotes from Tero users on X.
- Both `index.html` (Spanish) and `index-en.html` (English) share the same image files.