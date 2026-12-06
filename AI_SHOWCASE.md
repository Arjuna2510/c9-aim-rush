# AI-Powered Workflow Story — C9 AIM RUSH (DRAFT)

*Bonus Prize entry: Best AI-Powered Workflow Story (Cloud9 x JetBrains Hackathon 2026)*
*Status: DRAFT — to be finalized after the project is opened in a JetBrains IDE with the trial license (see prep.md). Do not submit this version as-is.*

## What we built
C9 AIM RUSH, a 60-second booth aim-trainer for Category 3 (Event Mini Game): a single self-contained `index.html` with a complete start → play → score loop, combo scoring, decoy discipline, and an offline local leaderboard — built to run for hours at a Cloud9 booth with zero setup.

## Build so far (agent-assisted)
- The game was drafted from a one-paragraph spec (spawn timing, combo rules, leaderboard persistence) and hardened through review: the trickiest fix was making verification deterministic — a `?selftest=1` mode runs scripted clicks through the same event handlers players use, proving scoring, combo, decoy penalties and leaderboard saves headlessly.
- Verification is automated, not manual: the self-test asserts exact scores (500 after a 4-chain, 1000 after a gold hit at ×2, 950 after a decoy, 71% accuracy after a decoy + a miss) instead of relying on playtesting.

## Planned JetBrains pass (before submission)
- Open the project in **JetBrains WebStorm** (trial / All Products Pack code from registration) and commit the genuine `.idea` folder as tooling evidence.
- Use WebStorm's live HTML/CSS/JS inspection and debugger to step through the combo-multiplier math and the end-of-round state flow.
- Run **AI Coding Agent Junie** for a review pass on the game loop and **JetBrains Air** for an accessibility/correctness check (including the keyboard path: Space/Enter to start/restart).
- Record the concrete findings of that pass here (what each tool caught or changed) — this section must describe real tool use, not the plan above.

## What AI did not do
Game design, scoring balance, the booth-readiness requirements (clean reset, offline leaderboard, no external assets) and the final verification were human decisions. Every AI suggestion was read, tested with the built-in self-test, and kept only when it passed.
