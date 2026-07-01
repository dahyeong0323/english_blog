# Validation

## Commands

```powershell
python -X utf8 'C:\Users\dahye\.codex\skills\.system\skill-creator\scripts\quick_validate.py' 'C:\Users\dahye\Documents\인생\링크드인v2\english-blog-push-clean-20260701-083936\english-blog-style-writer'
```

## Required Checks

- Confirm every changed path starts with `english-blog-style-writer/` before committing:

```powershell
git diff --name-only
```

- Confirm UTF-8 readability for all files in the Skill.
- Confirm `english_adapted_corpus_25_posts.md` contains all 25 usable English drafts.
- Confirm existing short gold examples still exist.
- Confirm copied Korean corpus files are unchanged.
- Confirm these artifact search terms appear only in this `VALIDATION.md` checklist and nowhere else in data files, prompts, examples, `SKILL.md`, or generated corpus assets: `filecite`, `turn0file`, `turn28file`, `turn50file`, `turn\d+file\d+`, `contentReference`, `oaicite`, escaped private-use citation markers.
- Confirm generated English examples and operational guides do not reproduce raw platform links, source UI remnants, raw tool output metadata, or file reference metadata.
