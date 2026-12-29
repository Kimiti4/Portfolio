# Portfolio design system — M1

**Owner:** Amos Kimiti  
**Repository:** [Kimiti4/Portfolio](https://github.com/Kimiti4/Portfolio)  
**Branch:** `portfolio/m1-design-system`  
**Status:** Design-system foundation implemented; homepage composition is M2.

## Creative direction

A dark, editorial engineering portfolio with a restrained technical palette. The visual language should communicate precision, curiosity and systems thinking without relying on excessive sci-fi decoration.

## Identity

- Display name: Amos Kimiti
- Monogram: AK
- Positioning: Software & AI Systems Engineer
- Supporting disciplines: Mechatronics, Robotics and Automation
- Core statement: Build systems. Measure them. Verify them. Improve them.

## Design tokens

| Token | Value | Purpose |
|---|---|---|
| Background | `#080b10` | Primary canvas |
| Surface | `#10151d` | Cards and navigation |
| Raised surface | `#1b2632` | Emphasis surfaces |
| Text | `#edf3f7` | Primary text |
| Muted | `#9aa9b7` | Supporting text |
| Primary | `#8ce0d5` | Interactive accent |
| Secondary accent | `#d6a96b` | Warm detail |
| Border | translucent cool grey | Separation and structure |

## Typography

- Display: Space Grotesk when available, with system fallbacks.
- Body: Inter when available, with system fallbacks.
- Headings use compact line-height and negative tracking.
- Eyebrows use uppercase, wide tracking and small type.

## Layout and components

- Maximum content width: 1160px.
- Responsive breakpoints: 860px and 640px.
- Navigation: sticky, translucent, blurred surface.
- Cards: low-contrast surfaces, thin borders, restrained hover lift.
- Primary actions: pill-shaped with mint accent.
- Secondary actions: transparent with subtle border.
- Reduced-motion preference is respected.

## Accessibility constraints

- Preserve semantic document structure and visible keyboard focus.
- Keep reduced-motion overrides.
- Maintain readable muted text and responsive layouts.
- Do not make hover the only way to reveal essential content.
- Interactive 3D must be optional enhancement, never a prerequisite for navigation or reading.

## Scope boundary

M1 establishes identity and reusable visual foundations in the existing static HTML/CSS project. It does not yet introduce a framework migration, 3D runtime, new interaction layer, or claims of completed responsive/accessibility testing. Those are subsequent implementation and verification tasks.
