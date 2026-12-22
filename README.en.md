# seven-questions

[繁體中文](README.md) | **English**

![A mysterious black box with seven peepholes leading to What, Why, How, Without, When, Trade-off and What if](assets/intro.png)

A skill for Claude Code and Codex that explains technical concepts, vulnerabilities, configurations and architecture decisions in a fixed seven-question format.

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
- Facts that change or are easy to misremember (version behaviour, default settings, security advisories) are checked against official sources first when the environment has a search or docs tool, with the source and date given. Without such a tool, or if nothing is found, they are marked unverified. Stable basics are not re-checked every time.
- Each section gives concrete consequences instead of vague words like "more secure" or "more efficient".
- It ties the answer to your actual project or environment where it can.
- It ends by listing which parts are inference and which you should verify yourself.

Note: the skill itself (`SKILL.md`) is written in Traditional Chinese and instructs Claude to answer in Traditional Chinese. To get answers in another language, change rule 2 in `SKILL.md`.

## Install

Copy the `seven-questions/` folder (it contains `SKILL.md`) into the skills directory of the tool you use:

| Tool | macOS / Linux | Windows |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `C:\Users\<your-username>\.claude\skills\` |
| Codex | `~/.codex/skills/` | `C:\Users\<your-username>\.codex\skills\` |

The result should be `<skills directory>/seven-questions/SKILL.md`. Start a new session afterwards so it gets loaded.

`SKILL.md` only uses the `name` and `description` fields, which both tools share. I have not verified how Codex invokes it (for example whether `/seven-questions` works); asking "explain X with the seven questions" should do.

## Use

- Type `/seven-questions` followed by the topic.
- Or ask directly: "Explain CORS preflight with the seven questions."

Not meant for: plain status reports (build passed, commit messages), quick one-command answers, or when you ask for a short answer.

## Example

See [examples/cors-preflight.md](examples/cors-preflight.md) (in Traditional Chinese). It was checked against MDN on 2026-12-22. Claims that match MDN are marked "MDN"; anything I could not match is marked unverified or inferred, and no server was tested.

## References

The seven questions (What / Why / How / Without / When / Trade-off / What if) were designed with reference to:

- 5W2H: Why, What, Where, When, Who, How, How much. Used for problem analysis and planning.
- Socratic questioning and Bloom's taxonomy: using questions to move through levels of understanding.
- Counterfactual thinking ("what if..."), which matches the last question.

This particular set and the way it is used were put together for this project; it is not a direct application of any one of the methods above.

The intro image uses the style of [ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) (MIT).

## License

[MIT](LICENSE)
