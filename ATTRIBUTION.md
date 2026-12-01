# Attribution

## Upstream work

- **Work:** Discernment Nudge (`discernment-nudge`)
- **Upstream author and copyright holder:** Anthropic, PBC. The upstream Apache license appendix states `Copyright 2026 Anthropic, PBC.`
- **Exact source URL:** https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/discernment-nudge
- **Upstream `SKILL.md`:** https://github.com/anthropics/skills/blob/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/discernment-nudge/SKILL.md
- **Pinned upstream commit:** `e4bb5d960d87126ff3b3a8af1a104b7db67560ba`
- **License:** Apache License, Version 2.0
- **License text:** https://www.apache.org/licenses/LICENSE-2.0

The complete upstream `LICENSE.txt` is preserved without modification at this plugin's root. No upstream `NOTICE` file was present in the pinned source tree, so no `NOTICE` file is added here.

## Kimi port

Kimi port by WestSen2, as recorded in the supplied selection metadata and generated plugin manifest.

Concrete changes made for this plugin:

1. Generated the Kimi skill-only plugin scaffold, manifest, and localization structure with `scaffold_selected.py` and the official Kimi plugin-builder generator. The generated manifest retains the supplied Apache-2.0 license designation and source metadata.
2. Adapted the generated `skills/discernment-nudge/SKILL.md` from the complete upstream skill. The once-per-conversation limit, substantive-answer triggers, exclusions, answer-specific question requirements, two-or-three-question limit, approximate 120-character limit, exact lead-in, plain-text format, and closing-placement rule are preserved.
3. Added explicit precedence for host system rules, product rules, and user instructions. If Kimi or another host requires conflicting response or closing behavior, the nudge is omitted rather than forcing the upstream format.
4. Kept the skill runtime-neutral and removed assumptions about a particular assistant runtime. The port names no Claude-specific tools, APIs, or runtime requirements and uses no external dependencies.
5. Expanded the generated frontmatter description so Kimi can identify the intended triggers and exclusions while retaining the host-precedence rule.
6. Fully translated the generated Simplified Chinese locale, including `tryPrompts` and `skillOverrides`, while preserving every generated key.
7. Added this attribution file and a `README.md` covering purpose, appropriate and inappropriate use, manual Kimi Code installation, and concrete examples.

No scripts, setup installer, hooks, external services, or runtime packages were added.
