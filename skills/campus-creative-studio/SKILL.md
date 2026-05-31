---
name: campus-creative-studio
description: >-
  Generate campus cultural creative images as standalone HTML/CSS art files.
  Use when user wants to create 校园文创, 校徽, 校园海报, 明信片, 贺卡,
  校园壁纸, 社交头像, 活动宣传图, or any campus-themed visual design.
  Supports four styles: 简约现代, 国潮中国风, 插画手绘, 科技赛博.
---

# Campus Creative Studio

Generate campus cultural creative images as **standalone HTML files** using pure HTML + inline CSS art. Zero dependencies, zero JavaScript — open in any browser to view.

## Workflow

```
- [ ] 1. Gather requirements (school, type, style, colors)
- [ ] 2. Select CSS techniques for the style
- [ ] 3. Generate complete HTML file
- [ ] 4. Save and verify in browser
```

### Step 1 — Gather Requirements

Ask the user for (skip any already provided):

| Parameter | Question | Default |
|-----------|----------|---------|
| **学校/主题** | Which school or theme? | Required |
| **类型** | 徽章/明信片/海报/壁纸? | Ask |
| **风格** | 简约/国潮/手绘/赛博? | Ask |
| **配色** | Color preference? | Derive from school colors or style |
| **尺寸** | Specific dimensions? | Type-dependent defaults below |
| **文案** | Any text to include? | School name + motto |

**Default dimensions:**

| Type | Dimensions | Notes |
|------|-----------|-------|
| 徽章/标志 | 400×400 | Square, centered |
| 明信片/贺卡 | 600×400 | Landscape |
| 海报 | 540×960 | Portrait, mobile-first |
| 壁纸/头像 | 1080×1920 / 800×800 | Phone wallpaper / avatar |

### Step 2 — Select CSS Techniques

Match techniques to style:

#### 简约现代 (Minimalist Modern)

**Background**: subtle `radial-gradient` with 2-3 tonal shifts, faint `repeating-linear-gradient` for pinstripe/linen texture
**Shapes**: `border-radius` circles, thin `border` lines, `box-shadow` with large blur for floating cards
**Typography**: sans-serif, `font-weight` mixing (300/600/900), generous `letter-spacing` on titles
**Decorations**: geometric dots, thin divider lines, `clip-path: polygon()` for chevrons/arrows
**Palette**: 2-3 muted tones + 1 accent. E.g. `#f8f9fa` bg, `#212529` text, `#4361ee` accent
**Richness boost**: stack multiple `box-shadow` values, use `linear-gradient` on borders via `border-image`, add subtle `background-pattern` with `radial-gradient` dots, add animations: `dot-blink`, `line-draw`, `fade-in-up` (see CSS Animation Guide)

#### 国潮中国风 (Guochao Chinese Style)

**Background**: `radial-gradient` ink wash blobs at varying positions, `linear-gradient` for paper aging effect
**Shapes**: double/triple `border` frames, `box-shadow` for 3D seal stamps, `clip-path` for fan/shield/bell shapes
**Typography**: mix `font-weight` (300 light body + 900 bold title), vertical `writing-mode: vertical-rl` for side text, `text-shadow` for ink bleed effect
**Decorations**: Unicode ornaments (◆ ▪ ◇ ☁ ☯ ▣ 回), SVG wave/lotus/cloud patterns, `border-image` for lattice frames
**Colors**: 朱红 `#8b0000`, 墨黑 `#1a1a1a`, 藏蓝 `#1a3a5c`, 鎏金 `#c8a050`, 宣纸米白 `#f5f0e8`, 靛青 `#2e4057`
**Richness boost**: layer 3+ background gradients, add `radial-gradient` light spots for depth, use `repeating-linear-gradient` for traditional patterns (回纹, 云纹), combine `border` + `box-shadow` + `outline` on frames, add animations: `seal-stamp`, `brush-reveal`, `cloud-drift`, `lantern-sway` (see CSS Animation Guide)

#### 插画手绘风 (Illustration Hand-drawn)

**Background**: pastel `linear-gradient` with multiple color stops, `radial-gradient` blobs for watercolor spots
**Shapes**: `clip-path` for organic blobs/leaves/clouds, `border-radius` 8-value syntax for irregular corners, `transform: rotate()` for casual tilt
**Typography**: mix sizes freely, `letter-spacing` irregular, use `text-decoration: underline wavy` or `dashed` borders for hand-drawn feel
**Decorations**: emoji as design elements, `border-style: dashed/dotted`, `box-shadow` layering for sticker/paper-cut depth, Unicode shapes (✿ ❀ ♪ ☆)
**Palette**: warm pastels + 1 bold accent. E.g. `#fff5f5` bg, `#ff6b6b` accent, `#ffd93d` secondary
**Richness boost**: multiple `box-shadow` layers (3-5 values), `radial-gradient` color splashes, `border-image` with gradient, mix `solid`/`dashed`/`dotted` borders, add animations: `petal-fall`, `butterfly`, `sway`, `pop-in`, `float` (see CSS Animation Guide)

#### 科技赛博风 (Tech Cyber Style)

**Background**: `linear-gradient` dark multi-stop (3+ colors), `repeating-linear-gradient` for grid/scanlines
**Shapes**: `clip-path: polygon()` for hexagons/shields, `border-radius` for rounded tech panels, `outline` + `border` double framing
**Typography**: `font-family: "Courier New", monospace` for data, sans-serif for titles, `text-shadow` multi-layer neon glow (3-4 shadow values)
**Decorations**: `repeating-linear-gradient` scanlines, `radial-gradient` ambient orbs, `linear-gradient` circuit lines, SVG wave patterns
**Colors**: dark base `#0a0e1a`, neon cyan `#00c8ff`, magenta `#ff00ff`, electric blue `#0066ff`, green `#00ffc8`, warm accent `#ff6600`
**Richness boost**: combine `box-shadow` + `outline` + `border` on every panel, add `radial-gradient` glow behind key elements, use `backdrop-filter: blur()` for glass, layer 3+ gradient backgrounds, add animations: `pulse`, `scan-rotate`, `glitch`, `neon-flicker` (see CSS Animation Guide)

### Step 3 — Generate HTML File

**Structure template:**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Title]</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      background: #f0f0f0;
      font-family: "PingFang SC", "Microsoft YaHei", sans-serif;
    }
    .canvas {
      width: [W]px;
      height: [H]px;
      position: relative;
      overflow: hidden;
      /* Main background */
    }
    /* All design elements as positioned children */
  </style>
</head>
<body>
  <div class="canvas">
    <!-- Layered design elements -->
  </div>
</body>
</html>
```

**Key rules:**
- ALL CSS inline in `<style>` tag, no external files
- Use `.canvas` as the design viewport with fixed dimensions
- Layer with `z-index` (background → mid-ground → foreground → text)
- Use `display: flex` + `justify-content` / `align-items` for centering text blocks
- Test that fonts fall back gracefully: `"PingFang SC", "Microsoft YaHei", "Noto Sans SC", sans-serif`

### Layout Rules — Prevent Text Overlap

**CRITICAL: Do NOT absolute-position all text elements.** Use a hybrid approach:

```
.canvas (position: relative, fixed size)
  ├── .bg-layer (position: absolute, z-index: 1-5) — decorative backgrounds
  ├── .content (position: absolute, full canvas, z-index: 10+)
  │     ├── .section-header (flex column, centered)
  │     ├── .section-body (flex column, centered)
  │     └── .section-footer (flex column, centered)
  └── .overlay (position: absolute, z-index: 20+) — scanlines, noise, borders
```

**Rules:**
1. **Group related text into flex containers** — never absolute-position individual lines of text separately
2. **Use `display: flex; flex-direction: column; align-items: center`** for vertical text stacks
3. **Minimum vertical gap between sections: 20px** — use `margin-top` or `gap`
4. **For side-by-side layouts**: use `display: flex; gap: Npx` or CSS Grid, not absolute left/right
5. **Absolute positioning ONLY for**: background decorations, decorative dots, corner accents, border frames
6. **Text sections need breathing room**: add `padding: 15px 0` to each text group
7. **Test with long text**: if school name is 6+ characters, use `letter-spacing: 2-4px` (not 10px+) and reduce `font-size`
8. **Vertical Chinese text**: limit to 6-8 characters per column, add `letter-spacing: 6-10px` for readability

**Anti-overlap checklist:**
- [ ] No two text elements share overlapping `top`/`bottom` ranges
- [ ] Each text group is a flex container, not individual absolute divs
- [ ] At least 20px vertical gap between major sections
- [ ] Long text (school name, motto) tested for overflow — use `max-width` + `text-align: center`

### Step 4 — Save and Output

Save as `[主题]-[类型]-[风格].html` in the current directory. Tell the user to open in browser.

---

## Type-Specific Guidance

### 徽章/标志 (Badge/Logo)
- Center composition, radial symmetry
- `border-radius: 50%` for circular badges
- Double-ring border: outer `border` + inner `box-shadow` or nested `div`
- School name along circle path: use `letter-spacing` + rotated spans, or straight text below
- Motto in smaller text beneath
- Shield shape via `clip-path: polygon()`

### 明信片/贺卡 (Postcard/Greeting Card)
- Landscape layout with left illustration / right text split
- Decorative border: `border: 3px double` or gradient border
- Stamp area: small square with `border` in top-right
- Handwriting-style font for personal message area
- Optional: `background-image` with CSS patterns (polka dots, lines)

### 海报 (Poster)
- Strong vertical hierarchy: title → visual → details
- Large bold title with `font-size: 2.5em+`
- Geometric decorative elements (circles, lines, triangles via `clip-path`)
- Info block at bottom: date, location, QR code placeholder
- High contrast: dark text on light or vice versa

### 壁纸/头像 (Wallpaper/Avatar)
- Full-bleed background with subtle pattern/gradient
- Central focal element
- Avoid text near edges (safe zone for rounded corners on phones)
- For avatars: circular `border-radius`, centered icon/monogram

---

## Quick Reference — CSS Art Techniques

| Technique | CSS Property | Use For |
|-----------|-------------|---------|
| Circle | `border-radius: 50%` | Badges, avatars, dots |
| Rounded rect | `border-radius: Npx` | Cards, buttons, tags |
| Triangle | `border` trick or `clip-path` | Arrows, decorations |
| Star | `clip-path: polygon(...)` | Badges, ratings |
| Blob shape | `border-radius` 8-value | Organic shapes |
| Ring | `border` + transparent bg | Badge borders, frames |
| Glow | `box-shadow: 0 0 Npx color` | Neon, emphasis |
| Text glow | `text-shadow: 0 0 Npx color` | Neon text |
| Gradient bg | `linear-gradient()` / `radial-gradient()` | Backgrounds, fills |
| Pattern | `repeating-linear-gradient()` | Grid, lines, stripes |
| Vertical text | `writing-mode: vertical-rl` | Chinese calligraphy |
| Clip shape | `clip-path: polygon/ellipse/circle` | Custom shapes |
| Glass | `backdrop-filter: blur(Npx)` | Glassmorphism |
| Layering | `position: absolute` + `z-index` | Composition |

---

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Forgetting `viewport` meta | Always include for proper mobile rendering |
| Using external fonts without fallback | Always chain: `"PingFang SC", "Microsoft YaHei", sans-serif` |
| Text unreadable over gradient | Add `text-shadow` or semi-transparent `background` behind text |
| Elements overflow canvas | Use `overflow: hidden` on `.canvas` |
| Only 2-3 CSS properties per element | Layer multiple properties for rich visuals (shadow + gradient + border) |
| Flat, empty design | Add subtle background patterns, decorative shapes, border treatments |
| Forgetting responsive centering | Use `display: flex` + `justify-content: center` + `align-items: center` on body |
| **Text overlapping** | **NEVER absolute-position individual text lines.** Group text into flex containers with `flex-direction: column`. See Layout Rules section. |
| **All elements absolute-positioned** | Use absolute ONLY for backgrounds/decorations. Text content must be in flex/grid flow containers. |
| **Monotonous backgrounds** | Layer 3+ gradient backgrounds at different positions. Mix `radial-gradient` + `linear-gradient` + `repeating-linear-gradient`. |
| **Single visual texture** | Each design needs at least 3 texture types: background gradient + pattern overlay + ambient glow/spots |
| **Too few decorative elements** | Minimum 8-10 decorative elements: dots, lines, shapes, symbols, borders. Vary opacity (0.05-0.4). |
| **Same opacity everywhere** | Vary opacity: bg patterns 0.03-0.08, mid decorations 0.1-0.2, accents 0.3-0.6, focal points 0.7-1.0 |
| **Flat color usage** | Every color should have 3+ shades. Use `rgba()` with varying alpha, not just solid hex colors. |
| **Monospace data looks fake** | Mix `font-family: "Courier New"` for data with sans-serif for labels. Vary font-size and weight. |

---

## Design Principles

1. **Layer composition**: Background → pattern/texture → main shape → decorative elements → text
2. **Color harmony**: 3-5 colors with varying opacity. Derive from school colors or style palette
3. **Typography hierarchy**: Title (large, bold) → subtitle → body → caption. Mix at least 2 font-weights.
4. **Visual balance**: Symmetry for formal (badges), asymmetry for dynamic (posters)
5. **White space**: Don't fill every pixel — let the design breathe
6. **Cultural authenticity**: 国潮 uses traditional motifs (clouds, waves, lattice); 赛博 uses grid, scanlines, neon

## CSS Animation Guide

Every design SHOULD include 2-4 subtle CSS animations. Pure CSS, no JavaScript. Copy relevant `@keyframes` + utility classes from `resources/components/animations.css` into your `<style>` tag.

### Animation Principles

- **Subtle, not distracting** — animations enhance the design, never overwhelm it
- **Respect `prefers-reduced-motion`** — always include the media query to disable animations for accessibility
- **Stagger timing** — use `animation-delay` via CSS custom property `--del` on elements so they don't all start at once
- **Limit count** — 2-4 animated elements per design, not everything moving at once
- **Match style** — cyber uses sharp/glitchy, handdrawn uses organic/swaying, guochao uses reveal/drift, minimal uses subtle/timing-based

### Per-Style Animation Picks

| Style | Recommended Animations | Avoid |
|-------|----------------------|-------|
| **简约现代** | `dot-blink`, `line-draw`, `fade-in-up`, `slide-in-left/right`, `underline-grow` | Heavy rotation, bouncing |
| **国潮中国风** | `seal-stamp`, `brush-reveal`, `ink-drip`, `cloud-drift`, `lantern-sway`, `ink-spread` | Fast glitch, neon flicker |
| **插画手绘** | `petal-fall`, `butterfly`, `sway`, `pop-in`, `float`, `wiggle`, `breathe` | Sharp cuts, data streams |
| **科技赛博** | `pulse`, `scan-rotate`, `glitch`, `neon-flicker`, `circuit-flow`, `data-stream`, `orbit`, `hud-scan` | Soft sway, pop-in |

### Animation Utility Classes

Each animation has a utility class. Set delay via `style="--del: 0.3s"`:

```html
<div class="anim-float" style="--del: 0.5s">...</div>
<div class="anim-seal-stamp" style="--del: 1s">...</div>
<div class="anim-pulse" style="--del: 0.2s">...</div>
```

### Animation Anti-Patterns

| Anti-Pattern | Why It's Bad | Fix |
|-------------|-------------|-----|
| Animating 5+ elements at once | Visual chaos, performance hit | Max 3-4 animated elements |
| `animation-duration` under 1s for loops | Flickering, seizure risk | Loops ≥ 2s, one-shots ≥ 0.4s |
| Same delay on all elements | Everything moves at once, robotic | Stagger with `--del: 0.2s`, `0.5s`, `0.8s` |
| Animating `left`/`top` | Triggers layout repaint, janky | Use `transform` instead |
| No `prefers-reduced-motion` | Accessibility violation | Always include the media query |

### Quick Usage Pattern

```html
<style>
  /* Copy the @keyframes you need from animations.css */
  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-6px); }
  }
  .anim-float {
    animation: float 4s ease-in-out infinite;
    animation-delay: var(--del, 0s);
  }
  /* ... more keyframes ... */

  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after {
      animation-duration: 0.01ms !important;
      animation-iteration-count: 1 !important;
    }
  }
</style>

<!-- Apply with staggered delays -->
<div class="cloud anim-cloud-drift" style="--del: 0s">...</div>
<div class="petal anim-petal-fall" style="--del: 1.5s">...</div>
<div class="petal anim-petal-fall" style="--del: 3s">...</div>
```

---

## Visual Richness Checklist

Every design MUST have ALL of these. Missing any = flat, boring output.

**Background layers (minimum 3):**
- [ ] Base gradient (2+ color stops)
- [ ] Pattern overlay (grid, dots, lines, noise at 0.03-0.08 opacity)
- [ ] Ambient glow spots (2-3 `radial-gradient` orbs at different positions)

**Decorative elements (minimum 8):**
- [ ] 3-4 small dots/particles at varying sizes and opacities
- [ ] 2-3 lines (horizontal, vertical, or diagonal)
- [ ] 2-3 geometric shapes (circles, hexagons, diamonds)
- [ ] 1-2 border/frame treatments (double border, corner accents)

**Typography variety:**
- [ ] At least 2 different `font-weight` values (e.g. 300 + 700 + 900)
- [ ] At least 2 different `font-size` levels per section
- [ ] Mix `letter-spacing` values (tight for body, wide for labels)
- [ ] At least one text effect: `text-shadow`, gradient text, or glow

**Color depth:**
- [ ] No flat solid colors alone — every color paired with `rgba()` variants
- [ ] At least one gradient on a major element (border, text, or background)
- [ ] Varying opacity across layers: 0.03 → 0.1 → 0.3 → 0.6 → 1.0

**Layered properties per element:**
- Each visual element should combine 2-3+ CSS properties:
  - `box-shadow: [shadow1], [shadow2], [shadow3]` (multiple values)
  - `border` + `outline` + `box-shadow` on frames
  - `background: linear-gradient()` + `border` on buttons/tags

---

## Resources

All resource files are in `resources/` relative to this skill directory.

### School Database — `resources/schools.json`

Pre-loaded with 15+ Chinese universities. Contains: `short` (简称), `en` (英文名), `motto` (校训), `founded`, `colors` (primary/accent/dark), `tags`, `dept` (就业部门).

**Usage:** Read the file, match user's school name, auto-fill all fields. If school not found, ask user for details and proceed.

### CSS Component Library — `resources/components/`

Reusable CSS snippets. Read relevant file(s) and copy sections into your `<style>` tag:

| File | Contents |
|------|----------|
| `animations.css` | **CSS animations** — universal (float, fade, pulse, drift, shimmer), cyber (scan, glitch, neon, circuit), guochao (seal-stamp, ink-drip, brush-reveal), handdrawn (petal-fall, butterfly, sway, pop-in), minimal (dot-blink, line-draw). Includes `prefers-reduced-motion` support. |
| `backgrounds.css` | Grid, dots, pinstripe, noise, scanlines, perspective floor, glow orbs, ink wash, mountains |
| `frames.css` | Simple/double/triple/glow frames, corners (gold/cyan/red), HUD lines, lattice bands, separators, dividers |
| `decorations.css` | Pulse dots, tech dots, particles, hexagonal grid, circuits, clouds, seals, data bars, progress rings, compass |
| `badges.css` | Circle/hex/shield emblems, info cards, tags, event labels |

### Style Templates — `resources/templates/`

Pre-built HTML skeletons per style. Each includes complete background layers, frames, decorations, and a `.content` flex container for your text:

| File | Style |
|------|-------|
| `guochao-base.html` | 国潮中国风 — 纸质底 + 水墨山 + 三重红框 + 回纹 |
| `cyber-base.html` | 科技赛博 — 深空底 + 透视网格 + HUD + 六边形 |
| `minimal-base.html` | 简约现代 — 纯白底 + 细线框 + 几何点缀 |
| `handdrawn-base.html` | 插画手绘 — 暖色底 + 水彩斑 + 虚线框 + 贴纸 |

**Usage:** Read template, replace `<!-- TODO -->` with actual content, adjust colors to match school.

### Unicode Symbols — `resources/symbols.md`

Decoration symbols categorized by style (国潮/赛博/简约/手绘). Copy directly into HTML. Includes number circled variants and divider combos.
