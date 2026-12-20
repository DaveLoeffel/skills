# skills

**Version:** 1.3 | 2026-12-20
**Author:** D. Loeffel

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2026-12-20 | D. Loeffel | Initial release |
| 1.1 | 2026-12-20 | D. Loeffel | `/reprompt` steps listed in the order the skill runs them. Credit, install table, and MIT license note kept. |
| 1.2 | 2026-12-20 | D. Loeffel | Opening names the skills repo. Repeated type line cut. Skill runs only when you type `/reprompt`. |
| 1.3 | 2026-12-20 | D. Loeffel | Opening names this repository. Ambiguous-prompt step says the agent rewrites the prompt. Term fields listed. `LICENSE`, `NOTICE`, and `skills/reprompt` linked. |

This repository holds agent skills from Dave Loeffel. The first skill is `/reprompt`. The agent rewrites the prompt you were about to send, using the expert words for what you are building.

## Table of Contents

1. [Credit](#credit)
2. [What `/reprompt` Does](#what-reprompt-does)
3. [Install](#install)
4. [License](#license)

## Credit

`/reprompt` is adapted from `/reframe` by Lauren Tan (@poteto).

Original skill: https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md

pstack is MIT licensed. Copyright (c) 2026 Lauren Tan.

Changes in this repository:

- The skill is named `/reprompt`.
- The agent rewrites the operator's prompt.
- After the rewritten prompt, the agent names the model, effort level, and speed that would work best with that rewritten prompt.

## What `/reprompt` Does

Type `/reprompt` with the prompt you were about to send.

The agent starts from your files, code, and description.

If the prompt could name more than one problem, the agent lists the two or three problems it could be, each with the one term that names it and the sign that would tell it apart from the others. Then it rewrites the prompt using the words for the most likely problem and says why it picked that problem.

1. It gives 8 to 12 terms, ranked by how much each would change what gets built. For each term it gives:
   - The word and its meaning in one plain sentence
   - The part of your description it names
   - One real project, paper, or system that uses the term that way, with a link
   - What the term lets you ask an agent for

   It opens every link and confirms the page uses the term that way. It cuts any citation it cannot confirm.
2. It picks 2 or 3 neighboring fields that solved the same shape of problem under other names. For each field it says what carries over, where the analogy breaks, and which terms come back.
3. It names what you did not mention but should care about.
4. It rewrites your prompt with the new words.
5. It names the model, effort level, and speed that would work best with the rewritten prompt.

The skill runs only when you type `/reprompt`. Send the rewritten prompt when you are ready.

## Install

Copy [`skills/reprompt`](skills/reprompt) into the skills folder your agent already loads.

| Agent | Copy the skill folder to |
|---|---|
| Cursor | `~/.cursor/skills/reprompt` |
| Claude Code | `~/.claude/skills/reprompt` |
| Grok | `~/.grok/skills/reprompt` |

Then start a new chat and type `/reprompt`.

## License

MIT. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE). The original `/reframe` copyright stays with Lauren Tan.
