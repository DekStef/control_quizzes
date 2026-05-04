# Control Systems Study Console

A self-contained study tool I built (with help from Claude) to drill myself
on quiz material from my Control Systems Engineering class. It compiles 70
questions across seven weekly quizzes into a flashcard-style web app with
shuffled questions, persistent progress tracking, and a dedicated mode for
re-drilling questions I previously got wrong.

## Features

- **Three study modes**
  - *Cumulative* — all 70 questions from the full semester, shuffled
  - *Last Three Quizzes* — the priority material flagged for emphasis
  - *Drill Past Mistakes* — only questions I've previously gotten wrong;
    answer one correctly and it leaves the pool
- **Shuffled every run** — both questions and answer choices are randomized
  on each session, so I learn the concepts instead of memorizing positions
- **Persistent across sessions** — saves to browser localStorage, so my
  mistake pool and attempt history stick around between visits
- **Attempt history** — keeps a log of every session with date, mode,
  score, and time taken (last 50 attempts)
- **Export / Import** — JSON-based backup so I can sync progress between
  my laptop and phone

## Topics covered

Pulled from my weekly class quizzes (Jan–Apr):
- Open- vs closed-loop systems, feedback, system properties
- Mechanical modeling, Newton's laws, free-body diagrams
- Laplace transforms and transfer functions
- First- and second-order system responses
- Block diagrams, signal-flow graphs, stability
- Routh-Hurwitz criterion
- P, PD, PI, PID controllers and design specifications
- State-space analysis, eigenvalues, canonical forms (CCF, OCF, DCF)
- State-feedback control

## Stack

Single static HTML file. No framework, no build step, no dependencies.
Just open `index.html` in a browser.

## Deployment

Deployed on Vercel. Optimized for both desktop and mobile (iOS Safari).
For best mobile experience: open the live URL and use Share → "Add to
Home Screen".