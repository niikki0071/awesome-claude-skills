---
name: skill-seekers
description: Converts documentation websites, GitHub repositories, and PDFs into Claude AI skills. Crawls source material, extracts the relevant content, and packages it into a SKILL.md-based folder ready to drop into Claude.ai, Claude Code, or the Claude API.
---

# Skill Seekers

Skill Seekers automates the tedious part of building a Claude Skill: collecting and structuring source material. Point it at a documentation site, a GitHub repository, or a PDF, and it produces a packaged skill folder you can use immediately.

## When to Use This Skill

- Turning a vendor's documentation site into a Claude Skill so Claude can answer questions grounded in those docs
- Packaging an internal wiki or handbook into a skill for your team
- Converting a GitHub project's README, examples, and reference docs into a usable skill
- Creating skills from PDFs such as research papers, manuals, or specifications
- Bootstrapping a draft skill that you can then refine by hand

## What This Skill Does

1. **Crawls the Source**: Walks documentation sites, repositories, or PDFs and extracts the meaningful content
2. **Filters and Cleans**: Strips navigation, ads, and boilerplate so only relevant material remains
3. **Structures the Output**: Generates a `SKILL.md` with frontmatter plus supporting files in a folder layout Claude expects
4. **Handles Multiple Sources**: Supports HTML, GitHub repos (via the GitHub API), and PDF inputs in one workflow
5. **Internationalization**: Includes Simplified Chinese (简体中文) documentation in addition to English

## Prerequisites

Install the package from PyPI:

```bash
pip install skill-seekers
```

Set an Anthropic API key (and optionally a GitHub token for higher rate limits):

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export GITHUB_TOKEN="ghp_..."   # optional, for GitHub sources
```

## How to Use

### Basic Usage

Convert a documentation website into a skill:

```
Use skill-seekers to turn https://docs.example.com into a Claude Skill named "example-docs"
```

Convert a GitHub repository:

```
Use skill-seekers on the github.com/owner/repo repository and save the skill to ./skills/repo-name
```

Convert a PDF:

```
Use skill-seekers to package ./papers/transformer.pdf into a skill called "transformers-paper"
```

### Advanced Usage

```
Use skill-seekers to crawl https://docs.example.com, restrict the crawl to /api/* paths,
and produce a skill in Chinese
```

## Example

**User**: "Use skill-seekers to turn https://docs.anthropic.com/en/api into a Claude Skill"

**Output**:
```
anthropic-api/
├── SKILL.md            # Frontmatter + skill instructions
├── references/         # Cleaned reference pages
│   ├── messages.md
│   ├── tool-use.md
│   └── prompt-caching.md
└── examples/           # Code samples extracted from the docs
    └── streaming.py
```

## Tips

- Provide a descriptive skill name; it becomes the folder name and the `name:` field in frontmatter
- Use a GitHub token when crawling repositories to avoid hitting unauthenticated rate limits
- Review the generated `SKILL.md` and trim anything that isn't useful before shipping the skill
- Re-run periodically when source documentation updates

## Common Use Cases

- Generating skills from API references for libraries Claude doesn't already know well
- Packaging onboarding docs into a skill for new hires to query
- Converting changelog archives or RFCs into searchable skill knowledge
- Building skills from conference talk PDFs or technical whitepapers

**Credit:** Built by [Yusuf Karaaslan](https://github.com/yusufkaraaslan). Source: [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers).
