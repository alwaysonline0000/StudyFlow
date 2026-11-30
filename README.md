# StudyFlow 2.1 — Start small. Get back on track.
A static classroom prototype for task initiation, focus and recovery. Open `index.html` in a browser; keep all files together. No installation or API key required.

## Demo
- Start mode: choose an example or enter a goal, select a barrier and energy level, and enter available minutes. Generate a first action, start/pause/reset the focus timer, make the task easier, or mark it done to reveal another action.
- Focus mode: enter one action, choose your energy and available time, run the timer and mark the session complete.
- Recovery mode: enter remaining workload and total available hours. The prototype shows any shortfall, suggested priority time budgets, and a first action. Try 8 hours of work with 6 available.
- The original full study planner is available at `planner.html` and retains its existing scheduling and missed-day functionality.
- `features.html` describes proposed pricing; no payment. `signup.html` simulates signup without storing or transmitting email.

## Limits
Rule-based English templates, not an AI model. One active execution goal, locally saved if browser storage is available. Timer is not persisted across reloads. Recovery budgets are estimates, not automatic estimates of actual task completion; update inputs and regenerate as circumstances change. Sessions end after the template sequence; the prompts are not verified course milestones. No accounts, backend, analytics, or payments. The premium features are proposals.

## Deployment
Upload the files (not the enclosing folder) to the GitHub repository root. GitHub Pages can serve the static site from main/root. Retain a backup of the previous release.

## Credits
StudyFlow concept: Zihao Cai and Yijin Wu. Prototype revised with AI coding assistance; disclose according to course requirements.

## Nov. 30 test status
Core mode switching, timer, one-minute step, completion, recovery shortfall, zero availability and mobile width passed isolated Chromium tests with inline source. Direct browser navigation was blocked in the test environment; multi-page links, storage persistence, original planner and deployment need live verification.
