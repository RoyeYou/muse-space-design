# Muse Spaces Design Archive

Design notes for my personal [Muse](https://muse.ai) spaces — a set of small daily-use web apps living in the Muse sidebar. Each space has its own color identity but shares one visual language.

## The shared visual language

**Glassmorphism + Soft UI ("清透质感")**

- Fluid gradient background, one hue family per space, darker towards the bottom
- Frosted-glass cards: semi-transparent white, heavy backdrop blur, large corner radius (24–32px), soft diffuse shadows, 1px translucent white border
- Oversized white headline typography, light weight mixed with bold / gradient-italic accent words
- Capsule (pill) tags, filters and tab bars in translucent glass; active state = solid white pill, dark text
- Circular glass icon buttons (favourite, copy, close)
- No heavy glass effect, no decorative clutter — hierarchy comes from light, transparency layers and whitespace
- Mobile-first, single column, generous padding; body text stays high-contrast white on dark gradient

## Spaces

| Space | Purpose | Palette |
|---|---|---|
| [每日冷知识 Daily Cold Knowledge](daily-cold-knowledge.md) | 3 sourced fun facts a day | Deep green → teal |
| [穿搭灵感库 Outfit Inspiration](outfit-inspiration.md) | 5 outfit looks a day from Instagram | Wine / plum → caramel |
| [AI 实践日报 AI Practice Daily](ai-practice-daily.md) | 1 actionable AI-engineering practice a day + GitHub Trending Top 10 | Clear light glass, soft blue glow |
| [趋势简报 Trend Briefing](trend-briefing.md) | 8 exploding search keywords a week | Warm beige + electric blue poster |
| [回国岗位扫描 China Job Scan](china-job-scan.md) | Daily job scan for returning to China | Editorial, data-dense |

## Screenshots

| 每日冷知识 | AI 实践日报 | GitHub 热榜 | 趋势简报 |
|---|---|---|---|
| <img src="screenshots/daily-cold-knowledge.png" width="220"> | <img src="screenshots/ai-practice-daily.png" width="220"> | <img src="screenshots/github-trending.png" width="220"> | <img src="screenshots/trend-briefing.png" width="220"> |

<img src="screenshots/outfit-inspiration.png" width="220"> 穿搭灵感库 · <img src="screenshots/muse-x-spongebob.png" width="220"> Muse × 海绵宝宝（[prompt](avatar-spongebob.md)）

## Design principles learned along the way

1. Anchor to real reference sites/screenshots, never invent themed decoration (film grain, collage lookbooks were rejected on sight).
2. Restraint reads as designed: one accent color, hairlines or glass layers, lots of whitespace.
3. State must survive leaving: tab, scroll position and filters persist across external-link round trips.
4. Content is the hero — images stay large and sharp inside glass cards, glass never blurs the content itself.
