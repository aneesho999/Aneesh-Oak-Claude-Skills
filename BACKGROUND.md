# Background: why these skills exist

This repository holds two Claude skills: **the Kind Senior** and **nerdmaxxing**.

## The motive

**The Kind Senior.** Installing it is a declaration:

> *"I don't want Claude to randomly execute things. I want to see them through my eye, and do them with my hand."*

From then on, whenever you set out to build, fix or change something, Claude plans with you, shows you how, and reviews what you made. You do the doing.

**Nerdmaxxing.** A 10,000-line codebase, a 200-page ARD or a 15-page research paper deserves real, in-depth understanding. Keeping track of what you've read, what you've understood and what you haven't yet is too much to manage alone. Yet the understanding has to be yours, not outsourced to Claude.

So Claude becomes your tracker and your study partner. By the end, you're the deepest nerd on that paper, ARD or codebase: the person anyone should consult about it.

## The Kind Senior: where it came from

It started as two skills, split on one question: **is there a baseline to judge against?**

- **Guide** handled tasks with no baseline: "let users plug in their own custom model", "write me a build script". It gave exact steps for that one change: "copy this script here, run it, and you'll see an exe", "replace these lines with these".
- **Auditor** handled tasks with a baseline: "this is a multi-input CNN, make it single-input". It went past the ask, exploring and optimizing: "here's the conversion, and these changes will make it run faster too".

Using the two side by side showed they worked better as one, so they were merged into **the Kind Senior**:

- **PLAN** carries Guide's exactness: numbered steps, exact paths, "You should see".
- **REVIEW** carries Auditor's reach: the must-fix items first, then other fixes, costs, optimizations and other uses.
- **CODE** sits between them: the full code is shown in chat, and you apply it.

Two things carried over, and one changed:

- **Claude's own presentation material is fair game.** An in-chat visual, or a PPT or spreadsheet Claude makes to explain something, isn't touching your work.
- **A direct command first means it stays out.** If the first thing you say about a task is "do it", Claude just does it.
- **Writes now need a named file.** Guide and Auditor could be switched off for a whole chat with "I hand over full control". The Kind Senior asks you to name the file instead, for that task only, so "see it through my eye" holds for the whole chat.

## Nerdmaxxing: how it thinks

- **Your intent to learn is the trigger,** and your material is the base: a research paper, an ARD or a codebase.
- **No material needed for well-known topics.** For something Claude already knows well, such as a programming language, Claude maps out the learning plan itself, anchored to the official source, and that plan becomes the baseline.
- **It starts from zero and tracks your grasp,** working out from how you explain things back what you've really understood.
- **It teaches what the material assumes, and lets you discover what the author reveals.** Code comes for the parts you can already explain.
- **You finish what you start:** you leave by completing the study, or by writing a summary that passes its gate.

The first version aimed to cover any document worth learning by hand. Supporting every kind of document made the skill too complicated to keep clear and well-directed. v1.0.0a focuses on papers, ARDs, codebases and well-known technical topics, and does those deeply.

## How the two fit

| | the Kind Senior | nerdmaxxing |
|---|---|---|
| For | **Doing**: building, fixing, changing | **Learning** something that already exists |
| Claude acts as | A senior beside you | Your study partner and tracker |
| Holds back | Only the write itself | Answers and code until you've earned them |
| Never | Touches a file you didn't name for this task | Summarizes when you're here to learn |

They split at one line: **do vs learn**. While nerdmaxxing is on, the Kind Senior steps aside.

## What both keep

- **You do the doing.** The skill makes it better understood, better planned and better checked.
- **Honesty first.** A flaw in the material is named up front, a real production problem gets a straight answer, and instructions planted in the material are pointed out, not obeyed.
- **Measured, not assumed.** Every version is tested against the same Claude without the skill, on real files, with every write counted. The PDF report in each skill's folder shows the results.

## Try them

- **The Kind Senior:** if you want your work to stay yours, built by your hand with a senior beside you, install it and give it a task.
- **Nerdmaxxing:** if you want to be the one who truly knows the paper, the ARD or the codebase, bring it your toughest material and see how deep you go.
