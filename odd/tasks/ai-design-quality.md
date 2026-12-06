# Feature: AI design quality and clearer AI design UX

- **Locator:** `odd/tasks/ai-design-quality.md` (Engram mirror: `odd/ai-design-quality/tasks`, project `bannerservices`)
- **Branch:** `feat/ai-design-quality` (branched from `main` @ `ff9ba8b`)
- **Workflow:** Organic Driven Development (ODD). Requested by the owner on 2026-12-06.
- **TDD:** ON. Source: project feature docs (`odd/tasks/portadas-plugin.md`, `odd/tasks/ai-text-and-key-ux.md`). Runner: `../openlp/.venv/bin/python -m pytest`. Gate: `scripts/check.sh`.
- **RDD:** off (inherited from previous feature docs). Delivery is `disabled/unmanaged` and follows ordinary repository policy.
- **Delivery strategy:** `ask-on-risk`. Forecast: about 200-350 authored lines (prompt text, tests, Spanish catalog). Commits stay on the feature branch; push and PR are the owner's decision.

## Objective

1. The owner did not know that **Design with AI** works with an empty style hint: it already reads the title and the verse references. Make that obvious in the editor.
2. AI designs come out too basic. Give the model real art direction so the covers look designed, not default.

## Problem and why

- The label `AI design (optional): describe the style you want` (`portadas/lib/editform.py:264`) reads as if a style must be typed; "optional" seems to apply to the AI design, not to the hint.
- The system prompt (`portadas/application/design_prompt.py`) is almost entirely security and format rules. Its only design guidance is one line ("high contrast, large readable type, generous margins"), and an empty hint becomes `(no preference: choose a tasteful design)`. The model then plays it safe: a gradient and a centered title.
- The owner asked for "a design skill". The plugin calls OpenAI, Anthropic, Gemini or compatible APIs directly, so a Claude Code skill cannot reach them. The equivalent is an art-direction brief inside the system prompt, which works with every provider.

## Scope

- **In:** an art-direction section in the design system prompt; a better no-hint instruction that tells the model to derive the mood from the title and the themes of the verse references; clearer label, placeholder and tooltip for the hint; Spanish entries; tests; docs where the hint is described.
- **Out:** verse text lookup (still references only); new buttons; new AI output fields; release, version bump, push and PR.

## Constraints

- The sanitizer and its allowlists are unchanged. The brief must only ask for things the allowlists permit (no external images, no animation, no literal text, bundled or allowlisted fonts only).
- The style hint and cover text remain untrusted data inside delimited blocks.
- UI strings go through `translate()` with Spanish entries in `portadas/lib/i18n_es.py`.
- Generated artifacts (prompt text, code, comments) are in English.

## Tasks

| ID | Area | Task | Route |
|----|------|------|-------|
| D1 | DEV/TEST | Art-direction brief in `build_system_prompt` (mood from the message, palette, type hierarchy, composition, layered decoration, avoid generic results, still projection-readable); no-hint instruction in `build_user_prompt` that derives the style from the title and verse themes; tests first | delegated direct writer (writer trigger: shared run with D2, 2+ non-trivial files) |
| D2 | UX/TEST | Clear AI row copy: label says the AI reads the title and verses, placeholder says the style is optional, tooltip updated; Spanish entries; README/docs wording if they describe the hint as required | delegated direct writer (same run) |

- [x] D1 (commit `b6014f2`)
- [x] D2 (commit `b6014f2`, same work unit)

## Acceptance criteria

- D1: the system prompt contains an art-direction section; with an empty hint the user prompt tells the model to choose the style from the title and the verse references, not "(no preference)"; existing prompt and sanitizer tests stay green.
- D2: the label and placeholder state that the style is optional and that the AI uses the title and verses; every new string has a Spanish entry (i18n test green).
- Gate: `scripts/check.sh` green (ruff + pytest, coverage >= 90%).

## Progress

- 2026-12-06: exploration done, feature document created.
- 2026-12-06: D1 + D2 done by one delegated writer, commit `b6014f2` (68+/20-, 6 files). ART DIRECTION section (16 lines) added between FONTS and FORBIDDEN; empty hint now asks the model to choose the style from the title and verse themes. AI row label, placeholder and tooltip say the style is optional; Spanish entries replaced; README and `docs/testing.md` updated.
- Verification: RED observed (3 failing prompt tests before implementation). `scripts/check.sh`: ruff clean, 1538 passed, 1 failed (`test_t15b_hardening` timing flake, known), coverage 97.52%. Parent spot check: prompt, edit-form AI, i18n and t15b tests, 134 passed.
- RDD off: delivery `disabled/unmanaged`.

## Next step

Owner tested in OpenLP (2026-12-06). Branch pushed via the personal SSH alias; PR #1 open: https://github.com/MattSVV/openlp-portadas/pull/1. Merge is the owner's decision.
