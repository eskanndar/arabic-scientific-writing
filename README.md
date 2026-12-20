# arabic-scientific-writing

A Claude skill for writing and proofreading Arabic scientific and academic text without common errors, based on the 150 topics of «نحو إتقان الكتابة باللغة العربية» by أ.د. مكّي الحسني.

- `SKILL.md` — instructions and workflow (corrected text + table of changes with rule numbers).
- `references/rules.md` — digest of the 150 rules: ✗ wrong ← ✓ right, the rule, an example.
- `scripts/check.py` — flags ~80 frequent fixed-expression errors: `python3 scripts/check.py file.txt` (self-test: `--test`).

The full text of the book is not included. If you own it, you can place it at `references/full-guide.md` with one `## N- title` section per topic.

## Install (Claude Code)

```bash
git clone https://github.com/eskanndar/arabic-scientific-writing ~/.claude/skills/arabic-scientific-writing
```
