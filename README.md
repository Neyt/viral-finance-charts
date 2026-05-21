# viral-finance-charts

A Claude skill that teaches the end-to-end workflow for creating viral finance and economic data charts for Instagram and TikTok — based on the workflow by @yunggeeski_.

## What It Does

When triggered, this skill guides Claude to help users:

- Pick a strong chart idea from 50 proven FRED data pair combinations
- Load economic data from FRED or Yahoo Finance using R
- Sanity-check the data before doing anything with it
- Transpose the data into the exact CSV format LivingCharts requires
- Export an animated video chart ready for Instagram/TikTok
- Write a three-line data-journalism caption with correct language and scope

## Tools Used in the Workflow

| Tool | Role |
|------|------|
| R + RStudio | Data loading, cleaning, and exporting |
| FRED API | Free economic data (GDP, CPI, rates, employment, debt) |
| Yahoo Finance | Stock and ETF historical prices |
| ChatGPT | Code generation, debugging, data transposing |
| LivingCharts | Animated moving chart video from transposed CSV |

## How to Install

1. Copy `SKILL.md` into your `.claude/skills/` directory:

```bash
cp SKILL.md ~/.claude/skills/viral-finance-charts.md
```

2. Restart Claude Code (or reload the skills directory if hot-reload is supported).

3. The skill will now be available in all Claude Code sessions.

## What Triggers This Skill

Claude will activate this skill when the user says things like:

- "Help me make a viral finance chart"
- "I want to visualize FRED data"
- "Create an economic chart for Instagram"
- "Show me how to use LivingCharts"
- "How do I make a moving bar chart from CSV?"
- "Build me a chart comparing mortgage rates and home sales"
- "I want to make charts like @yunggeeski_"
- "Generate an R script to download FRED data"
- "Make a viral chart for TikTok"
- "Help me create an animated chart video"

## Skill File

`SKILL.md` — main skill file with YAML frontmatter and full workflow documentation.

## Key Workflow Steps

```
1. Decide the idea (one sentence)
2. Describe to ChatGPT (explicit: source, frequency, format)
3. Pull data from FRED or Yahoo Finance
4. Force into date | value format
5. Sanity check (head / tail / summary — never skip)
6. Transpose into LivingCharts CSV format
7. Upload to LivingCharts and generate video
8. Export and run the one-watch test
9. Write the three-line caption
```

## Data Sources

- **FRED** (Federal Reserve Economic Data): https://fred.stlouisfed.org — free, no API key required for CSV downloads
- **Yahoo Finance**: Use quantmod or tidyquant R packages

## Design Principles

- Dark background, white text, thick lines
- Max 3 series per chart
- Y-axis starts at zero unless justified
- Direct line labels, not legends
- Title: short and declarative
- Video: slower than default speed, ending holds

## Credits

Workflow sourced from the guide "How I Make Viral Data Charts" by @yunggeeski_.

## License

MIT
