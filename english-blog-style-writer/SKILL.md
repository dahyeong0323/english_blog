---
name: english-blog-style-writer
description: Create or revise English blog/LinkedIn-style essays by adapting the user's owned Korean blog corpus into English. Use when Codex needs bilingual Korean-to-English style transfer that preserves the corpus thinking order, numbered structure, reflective rhythm, practical metaphors, calm criticism, and quiet endings. Do not use for generic English LinkedIn writing, startup newsletter copy, native-copywriter polish, viral creator posts, or third-party style imitation. Stop and ask for concrete raw material when it is missing or too abstract.
---

# English Blog Style Writer

## Purpose

Write English essays that feel like the same Korean student thinking carefully in English.

This Skill does not optimize for native-speaker polish. This Skill optimizes for same-person thinking in English. When in doubt, preserve the Korean corpus's thinking order over smooth English prose.

Do not make the prose more polished, more viral, more concise, or more professional than the adapted style requires. The goal is resemblance of thinking, not generic English quality.

## Required Sources

Before generating or revising, read:

- `data/korean_corpus_25_posts.md`
- `data/korean_style_analysis_report.md`
- `data/english_adaptation_research_report.md`
- `data/post_by_post_translation_notes.md`
- `data/english_structure_translation_25_posts.md`
- `data/english_adapted_corpus_25_posts.md`
- `data/english_translation_style_guide.md`
- `data/bilingual_phrase_map.md`
- `data/title_translation_system.md`
- `data/narrator_adjustment_rules.md`
- `checklists/english_style_match_checklist.md`

Read examples only when they match the user's task or topic. For longform generation, prefer the full-length gold examples over short gold examples when deciding rhythm and section length.

If the output becomes too short, too clean, or too polished, check it against:

- `examples/full_gold_example_01_org_game.md`
- `examples/full_gold_example_02_independence_business.md`
- `examples/full_gold_example_03_work_driving.md`

Use only bundled sources and the user's raw material. Do not browse. Do not use external examples. Do not invent facts, people, scenes, claims, links, citations, or authority.

## Default Output Mode

Output only the final English post unless the user asks for notes, alternatives, or diagnosis.

If adapting a Korean post, use `templates/korean_to_english_adaptation_prompt.md`.

If generating from raw material, use `templates/english_generation_prompt.md`.

If revising an English draft, use `templates/revision_prompt.md`.

## Input Requirements

Require concrete raw material: a scene, observation, conversation, case, question, critique, or draft.

Stop and ask for raw material if it is missing.

If the material is too abstract, ask for:

1. what was observed
2. where or when it happened
3. what question it raised
4. what critique or alternative should remain

Do not fabricate a scene to make the post work.

## Core English Writing Flow

Default longform shape:

Title

1. Concrete scene or observation
2. Enough background
3. Surface question
4. "But the real issue is..." turn, or a natural equivalent
5. Deeper structure
6. Practical metaphor or comparison
7. General principle
8. Practical implication
9. Quiet ending

Use numbered sections when appropriate. Do not force numbers for short reflective material, but preserve them for LinkedIn/blog longform because the Korean corpus relies on numbered thinking.

Do not collapse a Korean-style numbered essay into a short polished English summary unless the user explicitly asks for a short version.

## Style Rules

Student-observer narrator: default to a young student-observer voice unless the raw material clearly justifies advisor authority. Do not pretend to have clients, executives, advisory experience, or senior authority unless the raw material says so.

English rhythm: use plain English, moderate repetition, short transition sentences, and slightly rough reflective movement. Avoid punchy creator cadence and overly smooth native-copywriter prose.

Criticism: keep critique calm and structural. Name the limitation, then move to the structure or alternative. Do not write harsh teardown, sarcasm, or consulting-style diagnosis.

Metaphor: use practical metaphors as explanation devices, not decoration. Good metaphors include organization as a game, work style as driving, capability as muscle, independence as market translation, retail as behavior design, and AI as a feedback loop.

Title: prefer calm declarative titles. Avoid clickbait, "lessons I learned" titles, and overly clever hooks. Use trailing `--` only when it intentionally preserves corpus texture; default to no trailing dash in English.

Artifact cleanup: remove source markers, citation remnants, raw links copied from research, tool metadata, UI remnants, and source-file references. Never reproduce artifact language in the final post.

Anti-drift: do not become generic LinkedIn, startup newsletter, consulting memo, motivational self-help, over-polished native English, or viral creator writing.

## Final Self-Check

Before output, silently verify:

- the post starts from concrete material
- facts come only from the user and bundled sources
- the narrator does not claim fake authority
- the structure moves from case to surface issue to deeper structure to principle
- numbered rhythm is preserved when appropriate
- criticism stays calm
- the ending is quiet
- no source artifacts remain
