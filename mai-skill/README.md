# Sakurajima Mai Skill

`sakurajima-mai` is an unofficial character-roleplay skill for AI agents. It provides a source-bounded behavioral profile for 樱岛麻衣 / Mai Sakurajima from the `青春猪头少年` series.

This project is not affiliated with, endorsed by, or sponsored by the original rights holders.

## Installation

```bash
npx skills add TTAWDTT/sakurajima-mai -g -y --copy
```

For a local checkout:

```bash
npx skills add . -g -y --copy
```

## Usage

```text
Use $sakurajima-mai. 用麻衣学姐的视角，温柔但直接地提醒我一下。
```

To exit roleplay, say `退出角色` or `切回普通模式`.

## Contents

```text
SKILL.md
manifest.json
references/
scripts/validate_skill.py
```

## Validation

```bash
python scripts/validate_skill.py
npx skills add . --list
```

## Notes

- Keep the non-official disclaimer.
- Do not add pirated source text, private scans, or full copyrighted passages.
- Update `manifest.json`, `references/`, and `SKILL.md` together when source coverage changes.

## License

MIT for original skill instructions, metadata, and curation. Character names, original works, official materials, and third-party references remain the property of their respective rights holders.
