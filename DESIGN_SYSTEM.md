# DESIGN_SYSTEM.md — Tokens, Components, and Patterns

## Purpose
A design system prevents drift, reduces decision fatigue, and ensures the product feels like one coherent thing. This document is the single source of truth for visual and interaction design.

## Core Rule
**Every UI element must map to a token or component in this document. Ad-hoc values are not allowed.**

## File Structure
```
design-system/
  tokens/
    colors.md
    typography.md
    spacing.md
    radius.md
    shadows.md
    motion.md
  components/
    button.md
    input.md
    card.md
    ...
  patterns/
    forms.md
    navigation.md
    feedback.md
    empty-states.md
```

## Tokens

### Colors
Document the semantic palette:
```
- surface-primary: #FFFFFF
- surface-secondary: #F5F5F5
- surface-tertiary: #EAEAEA
- text-primary: #111111
- text-secondary: #555555
- text-tertiary: #888888
- accent-primary: <intentional brand color, not blue/purple by default>
- accent-secondary: <intentional secondary>
- feedback-success: #157F40
- feedback-warning: #B38600
- feedback-error: #C51D34
```

### Typography
```
Font pairing: <display font> + <body font>
Scale:
- hero: 48/56
- h1: 32/40
- h2: 24/32
- h3: 20/28
- body: 16/24
- caption: 12/16
```

### Spacing
```
Base unit: 4px
Scale: 4, 8, 12, 16, 24, 32, 48, 64, 96
```

### Radius
```
- small: 4px
- medium: 8px
- large: 12px
- pill: 999px
```

### Motion
```
- fast: 100ms
- normal: 200ms
- slow: 300ms
- easing: cubic-bezier(0.4, 0, 0.2, 1)
```

## Components

Each component spec must include:
- Purpose
- Anatomy (parts)
- States (default, hover, active, disabled, error, loading)
- Variants
- Accessibility requirements
- Usage do's and don'ts
- Code reference or storybook link

## Patterns

### Forms
- Label every input.
- Show inline validation after first attempt or on blur.
- Disable submit until required fields are valid.
- Show clear error messages, not just red borders.

### Navigation
- Current location is always visible.
- Deep links work and restore state.
- Mobile navigation is thumb-reachable.

### Feedback
- Loading states show progress.
- Success states are brief and dismissible.
- Errors explain what happened and how to recover.
- Empty states guide the user forward.

## Agent Rules

### MUST
- Use tokens for every visual value.
- Add new tokens only through design review.
- Document new components before using them.
- Maintain component usage examples.
- Ensure components meet accessibility targets.

### MUST NOT
- Hardcode colors, spacing, or typography values in components.
- Create one-off components that duplicate an existing one.
- Modify tokens without updating all dependents and documentation.

## Accessibility
- Minimum WCAG 2.1 AA compliance.
- APCA Lc ≥ 75 for body text, ≥ 45 for large/bold text.
- Keyboard navigable interactive elements.
- Screen reader labels for icons and images.
- Focus indicators are visible and consistent.
