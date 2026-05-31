# Campus Creative Studio

校园文创工坊 — 纯 CSS 校园文创图片生成器

Generate campus cultural creative images as **standalone HTML files** using pure HTML + inline CSS art. Zero dependencies, zero JavaScript.

## Features

- 4 styles: 简约现代 / 国潮中国风 / 插画手绘 / 科技赛博
- 6 types: 校徽 / 海报 / 明信片 / 壁纸 / 头像 / 贺卡
- 15+ university database with auto-matched colors & mottos
- 20+ CSS animations
- Pure HTML/CSS, open in any browser

## Install

### Via Plugin (Recommended)

In Claude Code:

```
/plugin install campus-creative-studio@<your-marketplace>
```

### Manual

Clone this repo and copy the skill folder:

```bash
git clone https://github.com/<your-username>/campus-creative-studio.git
cp -r campus-creative-studio/skills/campus-creative-studio ~/.claude/skills/
```

## Usage

After installation, the skill activates automatically when you ask Claude Code to create campus-themed designs:

- "帮我做一个浙大的国潮海报"
- "生成一个赛博风格的校徽"
- "Create a minimalist postcard for Peking University"

## Structure

```
campus-creative-studio-plugin/
  .claude-plugin/
    plugin.json              # Plugin manifest
  skills/
    campus-creative-studio/
      SKILL.md               # Skill instructions
      resources/
        schools.json         # 15+ university database
        symbols.md           # Unicode decoration symbols
        components/
          animations.css     # CSS animation library
          backgrounds.css    # Background patterns
          frames.css         # Border & frame components
          decorations.css    # Decorative elements
          badges.css         # Badge & emblem components
        templates/
          guochao-base.html  # 国潮 template
          cyber-base.html    # 赛博 template
          minimal-base.html  # 简约 template
          handdrawn-base.html # 手绘 template
      examples/
```

## License

MIT
