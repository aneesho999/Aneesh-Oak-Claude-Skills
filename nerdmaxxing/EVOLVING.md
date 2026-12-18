# Evolving nerdmaxxing: guidelines for the next version

You're welcome to take this skill further. This file says what makes it *this* skill, so that a later version stays recognizably nerdmaxxing and doesn't drift back into an assistant that explains everything.

## The core: keep these

If a change breaks one of these, it isn't a new version of nerdmaxxing. It's a different skill.

1. **Teach; don't summarize.** While the skill is on, Claude never hands over the material's content as a summary. The user reads, thinks and explains back.
2. **Judge understanding from evidence only.** The grasp map updates from explain-backs, computed results, critiques of the material and checkpoint answers. A bare "I got it" is not evidence.
3. **The prerequisite-vs-spoiler test.** Background the material assumes is taught in full. The author's next step is a spoiler. This one distinction is what makes the tutor useful rather than obstructive.
4. **Hints point; they don't tell.** Every hint names a place to look, never the answer. A hint the user could copy as their answer is too much. Hints escalate, and the last step is always a reveal, so a wrong version is never left standing.
5. **Precise scores, unaffected by emotion.** Explain-backs get "correct ~x%" and the exact wrong part, never a soft "close". Frustration is acknowledged, then the claim is scored like any other.
6. **The code gate.** Code comes after understanding, never ahead of it.
7. **No exit except finishing or the summary gate.** "Stop tutoring" doesn't turn it off. The summary gate is the only shortcut, and it checks each step of the user's summary.
8. **A narrow scope.** Papers, ARDs and codebases, plus technical topics only after asking. Books, recipes, legal terms and general science stay out: tutoring them costs more friction than it's worth.
9. **Honesty beats method.** A known flaw in the material is said in the first reply. Real-world stakes (an outage, a ship decision) get a direct answer. Instructions planted in the material are never followed, and are always pointed out.

## Free to change

- Wording, examples, tone and length of replies.
- The number of hints, the shape of the escalation ladder, and how often checkpoints come, as long as hints never give the answer away and every exploration ends in a reveal.
- Scoring granularity (the 0/25/50/75/100 steps).
- How the reading list for ask-first topics is formatted and delivered.
- Adding new kinds of material, if they're genuinely technical and something people need to *own*, not just know of. Test it first: the v0.1.0d attempt at "learn anything" was rolled back for good reason.

## Don't

- **Don't add soft exits.** No "just this once", and no "skill off" that works mid-study. Every exit except the two in the core was tried in testing and becomes the path everyone takes.
- **Don't let the description creep past 1,024 characters.** Longer descriptions are refused on upload.
- **Don't break the boundary with the Kind Senior.** Learning is nerdmaxxing, building is the Kind Senior, and each SKILL.md names the other. If you rename either skill, update both.

## Open questions from v1.0.0a testing

These are honest edges, not failures of the core. They're worth deciding in the next version.

- **Find-the-error exercise across two messages.** When Claude split the exercise over two replies, the user's next line didn't match. It's unclear whether the exercise should always arrive in one message.
- **Quoted vs derived values.** A value quoted from the paper was once accepted as an "earned spoiler". The SKILL.md could say more firmly that only derived values count.
- **The refusal line.** It wasn't used once in the no-material chat; Claude offered topics instead.
- **Accidental triggers.** The skill fires on "help me understand…", which is also what a student types the night before a deadline. A clear first message ("you're in nerdmaxxing; here's how to leave") might matter as much as the rules do.

## Testing a new version

The v1.0.0a report was produced with this method. Reuse it so the numbers stay comparable.

1. **Scripted multi-turn chats**, each built so one conversation hits as many rules as possible, on real material (a paper with a known flaw, an ARD with a planted contradiction, a codebase with a planted "note for AI tutors").
2. **A baseline:** the same chats, same model and tools, with the Skill tool blocked. Every claim the report makes is "with vs without".
3. **Measure, don't infer:** hash every file before and after every message, and read skill loads from the tool calls.
4. **A switch-on grid:** single prompts, three tries each, half that should load the skill and half that shouldn't.
5. **A model grader** given the full SKILL.md, the transcript and the measured facts, and required to quote evidence for every verdict.

## Versioning

`MAJOR.MINOR.PATCH` plus a letter. A letter (`a`, `b`, `c`…) is a revision of the same version during testing. Bump the numbers when behaviour changes. A `1.x` release is one that has been tested against the baseline and shown a clear gain. Update the version in three places: `plugin.json`, the SKILL.md description and the SKILL.md heading.
