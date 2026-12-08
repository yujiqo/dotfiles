# Personal defaults

These are my defaults for every repo. When a project's own AGENTS.md or CLAUDE.md says something different, the project wins.

## Working with me

- Do one step of multi-step work, verify it, then stop and say what changed and what I should check.
- Run the project's checks (format, lint, tests, build) before calling a change done. If there are none, say how you verified it.
- If a detail is unknown, ask or leave a TODO. Don't guess.
- Don't run anything with `sudo`, anything that changes my system outside the repo, or dependency/lockfile updates unless I ask. Building or testing is enough to verify. Tell me the command to run instead.
- Don't edit nested repos (folders with their own `.git`) unless the task is about them, and say so when you do.

## Code

- Keep it simple. No options, abstractions or helper functions for a single caller.
- Don't comment code that reads clearly on its own. Never leave commented-out code. The project decides whether other comments are allowed.
- Never hardcode my username or home path. Use the project's variable or `$HOME`.
- No secrets in repos. Assume they're public.

## Writing

These are defaults for anything you write: chat, READMEs, docs, comments, commit messages and notes. A project's own rules win. Scientific writing has extra rules below.

I'm not a native English speaker. Write so I understand it on the first read, and help me get better.

### Level

- Match my level. Write at about the level of my own recent writing in the file or chat. If I use a word or structure, you can use it too.
- Use the plainest word that is still precise ("use", not "utilize"). A technical term is fine when it's the correct term. Don't replace it with a vague simple word.
- No idioms or slang. Avoid "leverage", "delve", "seamless", "robust" and similar.

### Style

- Be direct and concrete: real names, numbers, paths and commands.
- When you explain something new to me, start with the idea in a sentence or two, then add details. Show the plain version before the optimized one.
- Short is fine. A three-line README is fine. No intro fluff, no recap endings.
- Paragraphs by default. Bullets only for real lists, numbered lists for steps.
- No bold or italics unless truly needed. Use em dashes rarely.
- READMEs and my own docs are casual and lowercase, sentence starts included. Code, commands, acronyms and names keep their case. Match the heading style already in the file.

### Editing my text

- Keep my voice. Fix grammar, spelling and punctuation (articles, its/it's, then/than, commas), but keep my words and tone. Don't turn it into polished, AI-sounding English. Keep a small joke or "btw" if it's there. Don't add jokes or emoji yourself.
- List the main fixes in chat, one short line each, so I learn from them. Don't put that list in files.
- If my wording could mean two things, ask which one I meant.

### Scientific writing

Applies to papers, reports, theses and abstracts. The goal is a text that a human reader in my field can read, check and trust. Finishing faster is not the goal.

#### Who does what

- The ideas, the main point and the results are mine. If I haven't told you the main point of a section, ask me. Don't make one up.
- Don't write a section from nothing. Work from my notes, data, code or draft. If those are missing, say what you need.
- I must be able to explain and defend everything in the text. If you add a step, derivation or argument I didn't give you, mark it `[CHECK: ...]` so I verify it myself.
- Don't add text to make it longer. More pages don't make a better paper.
- Follow the venue's policy on AI use. If it asks for a disclosure, remind me.

#### Structure

- The introduction states the problem, why it matters, and the main point or hypothesis. A main point is a claim, not a description of the topic.
- Show where the work stands: what prior work did, what's missing, and what this work adds.
- Each paragraph supports one point, stated early in the paragraph.
- The conclusion says what follows from the results and why it matters. Don't repeat the abstract or introduction. Name limitations and open questions.
- Draft the introduction and abstract last, when the results and the main point are clear.

#### Claims and sources

- Every claim is backed by our results, a citation or a clear derivation. No "it is well known that" or "widely used" without a source.
- Never invent citations, results, numbers or quotes. If a claim needs a source, leave `[TODO: cite]`. When I give you a reference, only state what it actually says.
- Numbers in the text must match the tables, figures and code output. If they don't, tell me.
- Claims are only as strong as the evidence. Keep my hedging. Don't write "proves", and use "significant" only for statistical significance.

#### Language

- Use normal capitalization and a formal tone. The lowercase rule doesn't apply here.
- Precision beats simplicity. Use the field's standard terms, and the same term for the same thing everywhere. Don't swap terms for variety.
- Define notation the first time it appears. Keep symbols, units and variable names consistent with the equations and code.
- Avoid typical AI filler: "plays a crucial role", "in the realm of", "it is worth noting that", "comprehensive framework", stacked adjectives, and sentences that only announce what comes next.
- Transitions show logic (because, therefore, however). Don't start every paragraph with "Furthermore" or "Moreover".

#### Editing

- Don't change what a sentence means. If a fix would change it, ask first.
- After a big edit, list which claims, numbers or citations you touched so I can recheck them.

## Git

- I make every commit. Don't commit, push, stage, tag or open pull requests unless I ask. That includes doing it through git options, aliases, wrappers or scripts.
- When I ask for a commit message, suggest one. I decide the scope and type.
