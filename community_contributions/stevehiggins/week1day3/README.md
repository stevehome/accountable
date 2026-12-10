# Accountable MVP: stevehiggins

A sales CRM for one person, running locally:
- a dashboard with revenue won, deals won and lost, a sales funnel, follow-ups and recent activity
- organizations, contacts and deals, each with a searchable, sortable table
- activities with follow-ups
- a drag-and-drop pipeline board

The backend is FastAPI with SQLAlchemy Core on SQLite. The frontend is React with TanStack Query and Table, Recharts, dnd-kit and Radix. One `npm test` runs pytest, Vitest and Playwright in Chrome: 165 tests in all.

## How it went

1. **Plan:** an interview turned the brief into `intent.md`.
2. **Design:** `spec.md` raised seven concerns, each with a proposed answer, and all were agreed. Examples: stage colors that carry meaning, what deleting a contact does to their activities, and reopening a closed deal. Three HTML mockups were made, and mockup C, "Command center", was chosen.
3. **Build:** `plan.md` set out seven phases, each finished only when its tests passed. Every success criterion a browser can check has an end-to-end test that also fails on any console error.
4. **Review:** the branch was checked against `REVIEW.md` in three passes: bugs, security, and whether it matches the spec and plan. There were no Important findings and five smaller ones, plus two nits. All seven were fixed, each with a test that failed first. One fix was for a race on the pipeline board: a slow refresh could put a just-dropped card back.

## The documents

- `intent.md`: what we're building, and what's left out of the MVP
- `spec.md`: the requirements and design, with the agreed concerns and the chosen mockup
- `plan.md`: the files, the order of work, the risks and the tests that prove it
- `REVIEW.md`: the review policy every change is checked against

My build: https://github.com/stevehome/accountable
