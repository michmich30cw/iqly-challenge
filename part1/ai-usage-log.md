# AI usage log - IQly (all parts, Part 1 in detail)

Tool: Claude (Anthropic). I used it as a builder, researcher and tester. I set the strategy, chose the hypotheses, pushed back on its output and made the trade-offs. Times are Israel time, Sun 2026-12-06 to Mon 2026-12-07.

## The calls I made (and where I overruled the AI or my own first draft)
- **Signup = email only, after the quiz.** Asked to choose the signup fields, I picked one field, at the highest-intent moment.
- **"Text heavy, feels like begging."** I rejected the first landing and gate and had them rebuilt visual-first (~60 words on the landing).
- **"Real yet luring."** I rejected the first question set. I asked for real IQ-test structures that still feel doable, which led to the ICAR item types.
- **Parked the redesign.** I had a bolder brand look built, looked at before/after, then kept the tested look for the submission.
- **Part 2:** I swapped out the obvious "signup after Q3" test (it's the brief's own example) for a partial score reveal.
- **Part 3:** I asked for ads based on why people take IQ tests, called the vertical ad "too text heavy" (cut to ~18 words), and asked for one coherent look from ad to signup.
- **Independent QA.** I had a separate review of the whole submission, then chose what to act on (see step 14).

## Part 1 step by step
| Step | What I asked | What the AI did | My call |
|---|---|---|---|
| 1. Brief | Shared the challenge page | Summarized the 3 parts and deliverables | Part 1 first. Read "AI Quiz Flow" as built with AI, no live AI calls |
| 2. Flow plan | "Design the flow from ad click to account, maximize CVR" | Proposed landing > 20 questions > scoring > gate > results | Gate after the quiz, email only |
| 3. Build | "One offline HTML file, mobile + desktop, config-driven for Part 2" | Wrote index.html (no libraries), questions, SVG visuals, scoring | No fake counters, no paywall after the email |
| 4. Question QA | "Double-check every answer" | Re-solved each question | Easy first, harder later |
| 5. Testing | "Click through it on a phone and a laptop" | Automated browser runs at 390px and 1366px, screenshots, JS errors | Blurred curve on the gate hinted at the score, so it went. Email button above the fold on phones |
| 6. Gate details | "What small things lift the gate?" | Email typo check, email keyboard, desktop autofocus, trust line | Kept all |
| 7. QA + research | "QA against their instructions, research best practices deeply" | Checked each requirement, researched quiz benchmarks, progress bars, form UX, 5 competitor IQ flows | Fast-to-slow progress bar, balanced answer positions (5 per letter) |
| 8. Visual landing | "Too text heavy, feels like begging. Only what's essential" | Rebuilt landing and gate with icons, color, a sample report | ~60 words on the landing, ~40 on the gate, kept the free-account step visible |
| 9. Questions | "Real yet luring, based on real IQ tests, no drop-off" | Rewrote the bank on ICAR types, 5 each, half visual, saw-tooth difficulty, no trick questions | Kept 20 questions, swapped Verbal for Spatial |
| 10. Brand look | "Make it stand out. Show me before you change" | Built a cream/violet/lime redesign with before/after shots | Parked it, not in the submission |
| 11. Stand-out pass | "Make it stand out from other candidates, QA again" | Funnel model, ?debug=1 reviewer view, START-HERE, offline speed check | Approved |
| 12. Write-up | Gave a sample of my writing for tone | Drafted the 1-page write-up | Edited and approved |
| 13. Live link | Asked for a live version | Built a hub page for all 3 parts and pushed it to GitHub | I turned on GitHub Pages and checked it loads |
| 14. External QA | Had an independent review score the whole submission, twice | Reproduced each finding in a real browser before changing anything | Acted on: score shown as an illustrative estimate (no ±7 range), no "email on its way" claim, session id that survives a reload (no double counting), "free account to see your full report" on the landing, real Terms/Privacy text, Back and double-tap bugs, top-level index.html, less dense write-ups with sources. Pushed back on: removing the scoring step (cut it to 1.5s instead) and rewriting the vertical ad tonight. Second round: one shared planning funnel for Parts 1 and 2, ?fresh=1 no longer restarts the quiz on reload, sources with titles and links, Part 3 traffic kept out of the control log. No new features or redesign at that stage |

Security note: an API key came with the invite email. It is not used or embedded anywhere in the deliverables. Everything runs in the browser with no API calls.
