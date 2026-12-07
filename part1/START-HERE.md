# IQly Part 1 - start here

**Open `iqly-flow/index.html` in any browser.** It's one file with no backend, no build step and no internet needed. It works offline and on phone or desktop.

**Live version:** https://michmich30cw.github.io/iqly-challenge/ (one hub page with Part 1, the Part 2 variants and the Part 3 ads).

## A 2-minute tour
1. Click **Start the test** and answer the 20 questions. Use 1-4 or A-D on a keyboard, or tap on a phone.
2. After a short "scoring" step you reach the **email gate**. Use a demo address like `reviewer@example.com`: nothing is sent and no data leaves your browser.
3. The **results** show an illustrative IQ estimate, percentile, bell curve and breakdown by area. The score isn't normed yet, and the screen says so.
4. **Terms** and **Privacy** (gate and footer) explain that this is a prototype and that nothing leaves the browser.

## Useful links (add to the end of the file's URL)
| Add | What it does |
|---|---|
| `?debug=1` | Reviewer view of the funnel: each step's conversion rate, CVR (accounts / visits), and how many people answered each question, so you can spot drop-off |
| `?fresh=1` | Start over from the landing page |
| `?h=free` or `?h=iqtest` | Changes the landing headline to match a different ad or keyword (message match) |

## How it's built for testing
- Every test setting lives in one `CONFIG` block at the top of the file. A Part 2 variant is a copy of the file with one value changed. Examples: `gateAfter` (where the email gate sits), `questionCount`, `allowSkip`, `progressCurve`.
- Every step logs an event (landing_view, quiz_start, q_answered, quiz_complete, gate_view, signup_complete, results_view). Each event carries a 30-minute session id (like a GA4 session, not a visitor id) that survives a reload, and landing views and signups count once per session, so a reload is not a new visit. They stay in the browser's localStorage. In production they would go to GA4 or a data layer.

## Files
- `IQly-Part1-writeup.pdf` / `.docx` - the 1-page write-up
- `ai-usage-log.md` - how I used AI, step by step
- `screenshots/` - mobile and desktop captures
