---
name: reprompt
description: "Rewrite the prompt using the expert words for what the operator is building, borrow words from neighboring fields that solved the same problem, then rewrite their prompt with them. Use for /reprompt."
disable-model-invocation: true
---

Rewrite the operator prompt using the expert words for what they are building. Start from their own files, code and description, not a summary.

If their prompt could name more than one problem, first list the two or three problems it could be, each with the one term that names it and the sign that would tell it apart from the others. Then rewrite the prompt using the words for the most likely one and say why you picked it.

1. To help the operator learn to think with more precission give 8 to 12 terms, ranked by how much each would change what gets built. For each, give the word and its meaning in one plain sentence, the part of their description it names, one real project, paper or system that uses it that way, with a link, and what it lets them ask an agent for.
2. Pick 2 or 3 neighboring fields that solved the same shape of problem under other names. For each, say what carries over, where the analogy breaks, and which terms come back.
3. Name what they didn't mention but should care about.
4. Rewrite their prompt with the new words.
5. Name the model, effort level, and speed that would work best with the rewritten prompt

Open every link and confirm it uses the term that way. Cut any citation you can't confirm. No padding.

Adapted from `/reframe` by Lauren Tan (@poteto). Original skill: https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md
