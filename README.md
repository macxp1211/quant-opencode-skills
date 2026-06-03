# Quantitative Trading Skills for OpenCode

Personal skills for [OpenCode](https://opencode.ai) tailored to quantitative trading workflows.

## Skills Included

- **`quant-feature-dev`**: End-to-end workflow for developing new factors/features — data validation, look-ahead bias prevention, rolling windows, IC analysis, backtest verification, and integration.
- **`quant-project-context`**: Quick-start checklist for understanding any quant codebase before coding.

## Installation

### Option 1: Clone + configure (recommended)

```bash
git clone https://github.com/YOUR_USERNAME/quant-opencode-skills.git
```

Then add the `skills` directory to your OpenCode config (`~/.config/opencode/opencode.json`):

```json
{
  "skills": {
    "paths": ["/path/to/quant-opencode-skills/skills"]
  }
}
```

### Option 2: Copy directly

```bash
mkdir -p ~/.config/opencode/skills
cp -r skills/* ~/.config/opencode/skills/
```

## Usage

Once installed, OpenCode will auto-discover the skills. Use them like:

```
/use_skill quant-feature-dev
/use_skill quant-project-context
```

Or trigger automatically by describing a task like "add a new yield feature to my backtest".

## Contributing

PRs welcome! To add or improve a skill:

1. Fork the repo
2. Edit the `SKILL.md` in `skills/<skill-name>/`
3. Ensure the frontmatter has `name` and `description`
4. Open a PR

## License

MIT
