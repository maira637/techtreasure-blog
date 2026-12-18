# TechTreasure Blog - Design Brief

**Theme:** Cyberpunk neon

## Color Palette
| Role | Colour | Hex |
|------|--------|-----|
| Background | Deep midnight navy | `#0b0b1a` |
| Panels / cards | Dark indigo | `#14142b` |
| Primary accent | Neon cyan | `#00f0ff` |
| Secondary accent | Neon magenta | `#ff2bd6` |
| Highlight | Electric yellow | `#f5ff3b` |
| Body text | Ice blue | `#d6e4ff` |

## Typography
- **Headings:** `Courier New`, monospace - gives a terminal / hacker feel, with wide letter-spacing and a neon glow (text-shadow).
- **Body text:** `Segoe UI`, Roboto, Helvetica, sans-serif - clean and readable on dark backgrounds.
- **Scale:** main title 2.6rem, card headings in monospace, body at 1rem with 1.65 line height.

## Layout Strategy
- Full-width **hero header** with a glowing magenta bottom border.
- Content is a single centred column (max-width 820px) built with CSS Grid so cards stack with equal gaps.
- Each post sits in a **card** with a cyan outline and soft glow.
- The navigation bar sits directly under the hero and stays simple: Home | Blog.
- One media query (max-width 600px) shrinks the title so the layout stays readable on phones.
