# seven-questions

[繁體中文](README.md)

A Claude Code skill that explains technical concepts, vulnerabilities, configurations and architecture decisions in a fixed seven-question format.

The goal is understanding you can use to make decisions and reason about changes, not just memorised definitions. Each question trains one ability:

| Question | Ability it trains |
|---|---|
| What: what is it? | Definition and concepts |
| Why: why is it needed? | Understanding the problem it solves |
| How: how does it work? | Underlying mechanism |
| Without: what happens without it? | Seeing its value |
| When: when should you use it? | Technical judgment |
| Trade-off: what are the costs and limits? | Architectural thinking |
| What if: what changes if a condition changes? | Logical reasoning |

## How it answers

- All seven headings are present, in a fixed order.
- Conclusions need evidence. Anything not read, not tested or only inferred is marked as unverified; the skill does not guess to fill a section.
- Each section gives concrete consequences instead of vague words like "more secure" or "more efficient".
- It ties the answer to your actual project or environment where it can.
- It ends by listing which parts are inference and which you should verify yourself.

Note: the skill itself (`SKILL.md`) is written in Traditional Chinese and instructs Claude to answer in Traditional Chinese. To get answers in another language, change rule 2 in `SKILL.md`.

## Install

Copy the `seven-questions/` folder (it contains `SKILL.md`) into Claude Code's skills directory:

- macOS / Linux: `~/.claude/skills/`
- Windows: `C:\Users\<your-username>\.claude\skills\`

The result should be `~/.claude/skills/seven-questions/SKILL.md`.

## Use

- Type `/seven-questions` followed by the topic.
- Or ask directly: "Explain CORS preflight with the seven questions."

Not meant for: plain status reports (build passed, commit messages), quick one-command answers, or when you ask for a short answer.

## Example

See [examples/cors-preflight.md](examples/cors-preflight.md) (in Traditional Chinese). It was written to show the format. **Its claims were not checked line by line against official documentation**, so verify before relying on it.

## Where the seven questions come from

I could not find an original source for this exact set (What / Why / How / Without / When / Trade-off / What if). It resembles, but is neither the same as nor derived from:

- 5W2H: Why, What, Where, When, Who, How, How much. Used for problem analysis and planning.
- Socratic questioning and Bloom's taxonomy: using questions to move through levels of understanding.
- Counterfactual thinking ("what if..."), which matches the last question.

If you know the real origin, please open an issue.

## License

[MIT](LICENSE)
