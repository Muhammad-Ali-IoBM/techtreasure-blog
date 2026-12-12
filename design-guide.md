# TechTreasure Blog – Design Guide

## Theme
**Cyberpunk Neon** – a dark, futuristic look with glowing neon text, inspired by retro-futuristic
city lights at night.

## Color Palette
| Role            | Color      | Hex       |
|-----------------|------------|-----------|
| Background      | Deep night | `#0d0221` |
| Primary (glow)  | Neon cyan  | `#05d9e8` |
| Accent          | Neon pink  | `#ff2a6d` |
| Body text       | Soft white | `#e0e0ff` |
| Links           | Ice blue   | `#d1f7ff` |
| Muted text      | Dusk grey  | `#7a7aa8` |

## Typography
- **Font family:** `"Courier New", monospace` for a terminal / hacker feel.
- **Headings:** neon cyan (H1) and neon pink (H2) with a `text-shadow` glow.
- **Body text:** soft white on the dark background for strong contrast and readability.

## Layout Strategy
- Single centered column, max width **800px**, so text lines stay easy to read.
- **Header:** site title and tagline, separated by a pink neon border.
- **Navigation bar** (added on the `feature-navbar` branch): sticky bar at the top with links to Home and Blog.
- **Content:** sections and posts in glowing bordered boxes with generous spacing.
- **Footer:** small muted copyright line.
- Responsive: the `viewport` meta tag and percentage-free max-width keep pages usable on phones.
