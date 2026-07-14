#  Editorial Illustration Agent Skill

AI-powered editorial illustration generation for WeChat articles and blog posts, using a consistent panda character IP.

## Features

- **Consistent Character IP**: Panda mascot with orange hoodie and "AI" badge
- **15-Step Workflow**: From article analysis to final publication
- **WeChat Cover Format**: Optimized 900×500px aspect ratio
- **Multi-Scene Generation**: Batch generation with consistency checking
- **Quality Gate**: All images scored ≥95 before publication

## Quick Start

1. Copy this directory to your project's `.claude/skills/` folder:
   ```bash
   cp -r editorial-illustration-skill .claude/skills/
   ```

2. Ask your AI assistant:
   > "用熊猫 IP 角色给我这篇文章配 3 张封面插图,主题是远程办公"

## Structure

```
editorial-illustration-skill/
├── SKILL.md              # 15-step workflow documentation
├── templates/
│   └── character.yaml    # Character IP definition
└── .gitignore
```

## Workflow (15 Steps)

1. **Article Analysis** - Extract key concepts
2. **Concept Extraction** - Identify sub-themes
3. **Meaning Analysis** - Abstract to concrete
4. **Visual Metaphor** - Find visual representations
5. **Theme Lock** - Lock core theme
6. **Character Bible** - Lock character design
7. **Character Mapping** - Assign poses and props
8. **Composition Planning** - Plan layout for each scene
9. **Style Lock** - Lock visual style
10. **Prompt Building** - Generate detailed prompts
11. **Prompt Review** - Quality check prompts
12. **Generate Master** - Create main character reference
13. **Generate Scenes** - Create N scene illustrations
14. **Consistency Check** - Verify character consistency
15. **Publish Review** - Score and approve

## Character Design

| Attribute | Value |
|-----------|-------|
| Species | Cartoon Panda |
| Body Ratio | 1:2.8 (slim tall) |
| Costume | Orange Hoodie with "AI" badge |
| Style | Editorial Flat Illustration |

## License

MIT
