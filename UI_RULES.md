# UI_RULES.md — Avoid the AI Look

## Purpose
AI-generated interfaces converge on the same visual average: purple-blue gradients, gray-bordered cards, Inter font, and glassmorphism. This document ensures our products look deliberate, human, and on-brand. [17](https://vibecodekit.dev/ai-slop-design)

## Core Rule
**If a user can tell AI designed the interface, the interface has failed.**

## AI Slop Tells (Banned by Default)
The following are prohibited unless explicitly approved by a designer:

### Color
- Purple-to-blue gradients
- Cyan-on-dark accents
- Neon accents on dark backgrounds
- Gradient text on headings or metrics
- Any gradient used as decoration rather than meaning
- Default Tailwind blue / shadcn gray as the brand palette

### Typography
- Inter, Roboto, Arial, Open Sans, or Geist as the headline font without explicit approval
- System font defaults for brand expression

### Effects
- Glassmorphism / backdrop-blur used decoratively
- Neon glowing card borders
- Colored 3–4px left-border strips on cards
- Drop shadows on everything

### Layout
- Three feature cards in a centered row
- "1 · 2 · 3" numbered step rows
- Hero sections with a badge directly above the H1
- Nested cards inside cards
- Everything wrapped in a gray-bordered card

### Icons & Copy
- Default Lucide / Feather icons without consideration of alternatives
- Excessive emojis in UI copy
- Generic AI-sounding labels like "Unlock your potential" or "AI-powered insights"

## Design Decision Requirements

### MUST
- Define a deliberate aesthetic direction before building UI.
- Lock color, typography, radius, spacing, and motion tokens in [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md).
- Choose colors based on the product's personality and users, not "safe" defaults.
- Use semantic color naming (`surface`, `text-emphasis`, `feedback-error`) over generic names.
- Verify contrast with APCA or WCAG before shipping.
- Design for the user's emotional state and context.

### MUST NOT
- Use blue or purple as the primary brand color by default.
- Add a gradient because "it looks modern."
- Use emojis as a substitute for icon design.
- Use dark mode by reflex; choose based on user context.
- Copy Dribbble / Linear / Vercel aesthetics without adaptation.

## Color Rules
1. The default brand palette may NOT be blue, purple, or any blue-purple gradient.
2. The palette is capped at three active hues plus a neutral ramp.
3. Every color must have a semantic purpose.
4. Background and surface colors must create clear hierarchy without relying on borders.
5. Dark mode is a deliberate choice, not a default.

## Typography Rules
1. Choose a display + body pairing with intent.
2. Limit font scales to a system (e.g., 6 sizes max).
3. Use weight and size, not color or gradients, to create hierarchy.
4. Ensure body text is readable at the device's minimum size.

## Layout Rules
1. Use whitespace and background shifts to create hierarchy before adding borders.
2. Cards are for grouping related actions, not for containing every element.
3. Avoid centering everything; align to a clear reading axis.
4. Touch targets must be ≥ 48dp on mobile.
5. Responsive design adapts to content and context, not just screen width.

## Icon Rules
1. Use a consistent icon set.
2. Icons must communicate meaning; decorative icons are removed.
3. Custom icons are preferred for signature moments.
4. Icons are sized consistently and aligned to the type grid.

## Motion Rules
1. Animations must serve a UX purpose (feedback, orientation, delight).
2. Avoid bounce/elastic easing as a default.
3. Respect `prefers-reduced-motion`.
4. Motion duration must feel intentional, not cosmetic.

## Copy Rules
1. Write like a human, not a landing-page generator.
2. Error messages explain what happened and what to do next.
3. Avoid hype words: "AI-powered," "revolutionary," "seamless," "unlock."
4. Empty states are storytelling opportunities, not just "No data."

## QA Pass
Before any UI is merged:
- [ ] Screenshot the rendered screen.
- [ ] Ask: "If I said a human designed this, would people believe me?"
- [ ] Check for any banned AI tells.
- [ ] Verify contrast ratios.
- [ ] Test on real device sizes.
- [ ] Confirm no emoji overload.

## Reference-Driven Design
When designing a new screen or flow:
1. Collect 3–5 reference designs that match the intended personality.
2. Extract patterns (spacing, color, type, motion) into tokens.
3. Apply tokens, not the reference's content.
4. Review against the banned list.
