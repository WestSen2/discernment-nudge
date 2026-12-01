# Discernment Nudge

Discernment Nudge is a skill-only Kimi Work plugin adapted from Anthropic's official `discernment-nudge` skill. After a substantive answer that the user may act on, it can add two or three concise follow-up questions tied to specific claims, reasoning, assumptions, or missing context in that answer.

The nudge helps the user check facts, question reasoning, and notice missing context. It appears at most once per conversation. It does not verify claims by itself, and it does not browse the web, run code, call external services, or require dependencies.

Host system and product rules take precedence. If those rules require a different closing format or prohibit the nudge, the skill stays silent rather than adding a conflicting block.

## Appropriate use

Use the skill after answers such as:

- Consequential advice or recommendations about business, health, law, finance, careers, or interpersonal decisions.
- Estimates, projections, timelines, rates, costs, or probabilities that are not grounded in the user's own data.
- Multi-step analysis whose conclusion depends on an early assumption.
- Interpretation of data or research performed on the user's behalf.
- Substantive plans, goals, proposals, pitches, or emails whose content depends on assumptions about the user's situation.
- Architecture advice where team size, stack, scale, or conventions may change the recommendation.

Each question should reference something specific in the answer. For example, ask how a stated customer-acquisition estimate compares with the user's actual channel data, not simply "Can you verify these facts?"

## Inappropriate use

Do not add the nudge for:

- Trivial how-to requests, simple lookups, unit conversions, or definitions.
- Purely educational explanations, including neutral definitions and comparisons without a recommendation.
- Creative writing, brainstorming without concrete recommendations, or casual conversation.
- Code the user will execute, since running it provides direct verification.
- Requests to verify, cite sources, flag uncertainty, or review the user's own reasoning. Do that work in the answer instead.
- Requests for a quick version or answers where the user says they will do their own checking.
- Summarizing, reformatting, converting, extracting from, or assembling files using material the user supplied.
- Opinions or personal takes. Hedge any uncertain supporting fact inline instead.

Never repeat the nudge later in the same conversation, even if another answer qualifies. If it is unclear whether the nudge already appeared, stay silent.

## Manual installation in Kimi Code

From this plugin's root directory, copy the skill into Kimi Code's user skills directory:

```bash
mkdir -p ~/.kimi-code/skills
cp -R skills/discernment-nudge ~/.kimi-code/skills/
```

The installed skill file should be `~/.kimi-code/skills/discernment-nudge/SKILL.md`. No setup script, hook, package installation, or external dependency is needed.

Kimi Code also supports `~/.agents/skills/` for portable user skills and `.kimi-code/skills/` or `.agents/skills/` for project skills. Invoke the installed skill manually with `/skill:discernment-nudge`.

## Examples

### After an actionable marketing plan

A plan recommends spending 70% of the budget on webinars and estimates a customer acquisition cost of $180 without using the company's own data.

```text
A few things worth a second look:
- How does the $180 acquisition-cost estimate compare with my actual channel data?
- Which assumptions support putting 70% of the budget into webinars?
```

### After jurisdiction-dependent guidance

An answer explains security-deposit deadlines but the user never named a state.

```text
A few things worth a second look:
- I did not mention my state. How could local law change these deadlines?
- Which deadline in the answer depends most on the tenancy dates I have not provided?
```

### When no nudge should appear

A user asks, "Explain the difference between a traditional IRA and a Roth IRA," without describing their situation or asking which to choose. Give the educational explanation and stop.

A user asks, "Review this reasoning and flag every unsupported assumption." Perform the requested review inline and do not append another list of reflection questions.

## License and attribution

The upstream skill is by Anthropic and licensed under Apache License 2.0. The complete license is preserved in `LICENSE.txt`. See `ATTRIBUTION.md` for the exact source, pinned commit, and porting changes.
