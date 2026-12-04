# Liberty Oral Surgery · Online Health History (demo)

A working demo of the patient health history form, rebuilt from the paper form (April 2026) as a mobile-first, step-by-step web form.

**Demo only.** Answers stay in the visitor's browser and are not sent anywhere. Don't enter real patient information.

![Mobile screens](preview-mobile.png)

## What it does
- 10 short steps with a progress bar and "steps left" countdown
- Tap-to-answer Yes/No questions; follow-ups appear only when needed
- Health conditions grouped by topic with a separate "None of these"
- Gentle orange reminder for missed questions, red on a second try
- Review page with Edit links, then e-signature
- Works on phone and desktop; keyboard and screen-reader friendly

## For developers
Everything is in one file, `index.html` (HTML, CSS and JavaScript, logo embedded).

The `submit()` function builds a JSON payload of the answers. Before going live:
1. POST that payload to the practice's secure, HIPAA-compliant endpoint (see the TODO in `submit()`).
2. Remove the demo banner, the "see the data" panel on the confirmation screen, and the `noindex` tag.
3. Confirm the typed-name e-signature meets the practice's requirements.
4. If save-and-resume is wanted, store drafts server-side (not in the browser).
