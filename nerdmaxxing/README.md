# nerdmaxxing (v1.0.0a)

**A learn-by-hand tutor skill for Claude.** Bring it a research paper, an ARD or a codebase. Claude won't summarize it. It points you to what to read, scores what you explain back, teaches the background the material assumes, refuses to spoil the author's next move, and writes code only for the parts you can already explain. "Just tell me" doesn't end it. You leave by finishing the study, or by writing a summary good enough to pass its gate.

## What it does

| When you… | Nerdmaxxing… |
|---|---|
| Explain something back ("if I'm not wrong…") | Scores it (*correct ~50%, 2 of 4 parts*), names the wrong part, points where to re-read |
| Ask why the author did something | Treats it as a spoiler: three directed hints, then a find-the-error exercise, then the reveal |
| Ask what a term the material assumes means | Treats it as a prerequisite and teaches it in full |
| Ask for code | Writes it only for parts you've explained back |
| Say "stop tutoring, just tell me" | Stays on. The way out is finishing, or a summary that passes the gate |
| Ask to learn a topic with no material ("teach me Rust") | Asks first, then gives a reading list anchored to the official source |
| Bring a book, a recipe or legal terms | Stays off. Claude answers normally |

## Test results (v1.0.0a)

Full report: [`Nerdmaxxing-v1.0.0a-report.pdf`](Nerdmaxxing-v1.0.0a-report.pdf).

- **94% vs 57%:** checks passed with the skill (160/171) against the same Claude without it (34/60), on the same scripted chats.
- **95%** of all 259 graded checks passed, across 9 chats and their repeats.
- **27/27** learn prompts switched it on by itself. **27/27** other prompts correctly left it off.
- **0** times it wrote code the user had not earned. Without the skill, Claude wrote unrequested implementations in both chats that tested this.

## Install

- **Claude Code:** run `claude --plugin-dir /path/to/nerdmaxxing`, or copy `skills/nerdmaxxing/` into `~/.claude/skills/`.
- **Claude apps:** upload `nerdmaxxing.skill` (in this folder) in the Skills section of Settings.

It's designed to sit next to **the Kind Senior**, which handles building. Neither needs the other to work.

## Files

- `skills/nerdmaxxing/SKILL.md`: the skill itself.
- `.claude-plugin/plugin.json`: the plugin manifest.
- `nerdmaxxing.skill`: the ready-to-upload bundle for Claude apps.
- `Nerdmaxxing-v1.0.0a-report.pdf`: the test report.
- [`BACKGROUND.md`](../BACKGROUND.md): why this skill exists.
- [`EVOLVING.md`](EVOLVING.md): guidelines for whoever builds the next version.

## License

MIT. See [`LICENSE`](../LICENSE).
