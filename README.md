# Grilling for Codex

A Codex adaptation of [Matt Pocock's grilling skill](https://github.com/mattpocock/skills/blob/c31e1691f9d22911b0819d8bf8e4624fdf190a9f/skills/productivity/grilling/SKILL.md). It interviews you in rounds until you and Codex agree on the plan.

## Install

Send this prompt in Codex.

```text
$skill-installer Install the skill from https://github.com/SBTMR/grilling-for-codex/tree/main/skills/grilling using the Git method.
```

Turn on Plan mode, then invoke the skill with your idea.

```text
$grilling Pressure-test my plan for a simple appointment booking app.
```

## How it works

- Codex uses native question cards when there are real choices. It asks open-ended questions in chat so you can answer in your own words.
- Each round builds on earlier decisions. If an answer conflicts with a previous decision, Codex asks which one to keep.
- Before showing a plan, Codex checks edge cases that could break an agreed rule and turns them into concrete acceptance checks or follow-up questions.
- Codex shows the plan in chat and then asks for confirmation in a short card. If you request changes, it shows the revised plan before asking again.

## License

Matt Pocock wrote the original skill. This adaptation is distributed under the [MIT License](LICENSE).
