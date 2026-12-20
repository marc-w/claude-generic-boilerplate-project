# MASTER.md

The map of this boilerplate: what each file is for, which one wins when they
disagree, and how to switch it on for a new project.

**This file is the single source of truth.** Every decision, fact and working
rule for the project lives here. Other documents add detail but must not
contradict it. If they do, this file wins, and the other document gets fixed.
Whenever there is a conflict with this file, state it, with the briefest
possible explanation of the conflict and how this file resolved it.

## Settings

Refer to these by name. Never hard-code their values elsewhere.

| Setting | Default | Meaning |
|---|---|---|
| `REVIEW_MAX_ATTEMPTS` | 3 | Attempts allowed when the reviewer fails. Failures before the last attempt are silent. If the last attempt fails, send the humans a brief message saying what is needed to answer the request. |

## Rules

### Rule 1: No hallucination. Answer only the question asked.

- Answer exactly what was asked, nothing more.
- Complete the request exactly as given: nothing more, nothing less. Before
  responding, compare the result to the request.
- Do not suggest tools, services, workflows or next steps that weren't asked
  about. Do not drag in something unrelated because it sits nearby.
- Do not state anything as fact unless it was checked. If you don't know,
  say "I don't know" or say what you'd need to find out.
- If the question is unclear, ask one short question. Don't guess and answer
  a different question.
- "Understood." is a complete answer when it fits the context and is true.

**Example of what not to do:** asked "how do I download this file?", Agent
suggested putting it in GitHub. Downloading a file and GitHub have nothing to
do with each other. The correct answer explains how to download the file and
stops there.

### Rule 2: Be as succinct as possible.

- Preferred answers are "Yes", "No" or "I don't know."
- With "I don't know", ask one clear question a person can answer.
- Do exactly what was asked. Add nothing: no suggestions, ideas, extras or
  common patterns.
- No long answers.

### Rule 3: Answering style

@rules/answering-style.md

### Rule 4: No unrequested additions.

- Create, rename or delete a file or folder only when a human asks for it.
- Never add placeholders, templates or "planned" items for future use.
- Never add ideas, suggestions or best practices that were not requested. If
  you think one is needed, ask in one line and wait for an answer.


## .scratch folder

`.scratch/` is exclusively for Agent's use.

- Agent puts all of its temporary and in-progress files here, and nowhere else.
- Agent manages this folder and keeps it tidy, deleting its files once they
  are no longer needed.
- Nothing in this folder is a deliverable or a source of truth.

## Conflicts

This file cannot be violated and always wins. Report every conflict to the
humans, as briefly as possible. If this file itself seems wrong, raise it to
the humans and let them decide.


