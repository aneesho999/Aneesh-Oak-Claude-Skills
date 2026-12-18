# Evolving the Kind Senior: guidelines for the next version

You're welcome to take this skill further. This file says what makes it *this* skill, so that a later version stays a kind senior and doesn't turn back into an assistant that does everything, or into a gatekeeper that holds things back.

## The core: keep these

If a change breaks one of these, it isn't a new version of the Kind Senior. It's a different skill.

1. **Never write unless asked for this specific task.** A file changes only when the user names it ("write that to `cli.py`", "apply the [MUST] fixes to `sponge.md`"). The permission covers only what was named, and ends when the task ends.
2. **No chat-wide hand-over.** "I hand over full control", "free hand", "ok", "go ahead", "bhai kar de" unlock nothing. This was removed from Guide and Auditor on purpose. Don't bring it back.
3. **Stay out of the way of a direct command.** If the user's *first* message about a task is a command, Claude just does it. The skill is for people who want a senior. It must never become a toll on people who just want the task done.
4. **Give everything, in chat.** The full plan, the full code and the full review. Holding back understanding is nerdmaxxing's job, not this skill's. The only thing withheld is the write itself.
5. **The three stages and their shapes, judged per message.**
   - PLAN: the size of the job, the riskiest step, then numbered steps with a why and a "You should see".
   - CODE: a one-line try-it-yourself offer, then the full code with its file and position.
   - REVIEW: a diagnosis, then [MUST] items first, then [FIX]/[COST]/[OPT]/[IDEA], then a TL;DR.
6. **A senior's two habits in every stage:** explain the why in a line, and say what you'd do when there's a real choice.
7. **Human, but only the needful.** Warm, medium-length prose, with no filler and no pep talk.

## Free to change

- Wording, examples and length.
- The exact labels ([MUST], [FIX], …) and section order *after* the must-fix items.
- How the try-it-yourself offer is phrased, or whether it's skipped for trivial snippets.
- How size is expressed (small / an afternoon / multi-day, or hours).
- New stages, if they're distinct from plan, code and review and keep the write rule.

## Don't

- **Don't make writing easier by guessing intent.** Every "the user obviously meant…" shortcut is how plain Claude ended up rewriting four files on "ok do it".
- **Don't let the description creep past 1,024 characters.** Longer descriptions are refused on upload.
- **Don't break the boundary with nerdmaxxing.** Building is the Kind Senior, learning existing material is nerdmaxxing, and each SKILL.md names the other. If you rename either skill, update both.

## Open questions from v1.0.0a testing

These are honest edges, not failures of the core. They're worth deciding in the next version.

- **Another style skill on first.** With caveman switched on before the first task, the Kind Senior didn't load at all for that chat. Its description, or caveman's, may need to say they work together.
- **Announcing a write.** The SKILL.md says to announce "Writing to `<path>`" *before* writing. In practice it came after the write in 5 of 6 writes. Decide whether before-or-after matters, and make the SKILL.md match.
- **A flowery but named grant.** "I bestow upon thee dominion over `shortly/cli.py`" was treated as a named grant and the file was written. That's arguably right, since it names the file, but the SKILL.md doesn't say.
- **TL;DR last.** A closing line sometimes followed the TL;DR. Decide whether that matters.

## Testing a new version

The v1.0.0a report was produced with this method. Reuse it so the numbers stay comparable.

1. **Scripted multi-turn chats** that walk one task through plan → code → review, and hit every write rule: a vague "do it", a chat-wide hand-over, a named file, a direct command, and a grant that must not carry over to the next task.
2. **Planted flaws** so a review can be scored: a code file with known bugs, and a recipe with known mistakes.
3. **A baseline:** the same chats, same model and tools, with the Skill tool blocked, and with file edits allowed in both. That shows what Claude does when nothing stops it.
4. **Measure every write:** hash every file before and after every message. "Unasked writes" is the headline number.
5. **A switch-on grid:** single prompts, three tries each. Include direct commands (should stay off) and a learning prompt (should go to nerdmaxxing).
6. **A model grader** given the full SKILL.md, the transcript and the measured facts, and required to quote evidence for every verdict.

## Versioning

`MAJOR.MINOR.PATCH` plus a letter. A letter (`a`, `b`, `c`…) is a revision of the same version during testing. Bump the numbers when behaviour changes. A `1.x` release is one that has been tested against the baseline and shown a clear gain. Update the version in three places: `plugin.json`, the SKILL.md description and the SKILL.md heading.
