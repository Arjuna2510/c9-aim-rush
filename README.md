# C9 AIM RUSH — Cloud9 Booth Aim Trainer

A fast-paced, booth-ready aim-trainer mini-game for the **Cloud9 x JetBrains "Sky's The Limit" Hackathon 2026**, Category 3 (Event Mini Game).

## Play
Open `index.html` in any modern browser — no build step, no server, no internet needed. Or serve it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

## How it works
- **60-second rounds.** Click the blue targets (100 pts) and small fast gold targets (250 pts).
- **Red decoys cost 50 pts** — don't click them.
- Chain hits within 1.2 s to build a combo multiplier up to **×5**.
- Mouse-only controls. One click to start, one click to play again.
- **Local leaderboard:** the top 8 scores are stored in `localStorage` — no Wi-Fi needed, perfect for a booth display. Enter your 3-letter tag on the score screen to save.
- Sound effects are generated with WebAudio (no audio files). Mute with the SOUND button.

## Scoring
| Action | Points |
|---|---|
| Blue target | 100 × combo |
| Gold target | 250 × combo |
| Red decoy | −50, combo reset |
| Clicking empty arena | miss (breaks combo, hurts accuracy) |

Combo: every 4 chained hits raises the multiplier by ×1 (max ×5). Ranks: 6000+ BOOTH LEGEND, 4000+ SHARPSHOOTER, 2500+ SOLID AIM, 1200+ WARMING UP, below ROOKIE REFLEXES.

## Self-test
Open `index.html?selftest=1` — a scripted round runs through the same handlers a player uses (chained hits, gold hit, decoy, arena miss, end screen, leaderboard save) and prints PASS/FAIL for each assertion into the page and the document title.

## Built with
Vanilla HTML/CSS/JavaScript — a single self-contained file, zero dependencies, zero external assets. Tooling story (JetBrains IDE pass): see `AI_SHOWCASE.md` — the IDE session runs after trial activation, before submission.

## License
MIT — see `LICENSE`.
