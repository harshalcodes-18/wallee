# Wallee Design System

## 1. Design Philosophy

Wallee is designed as a premium, dark-themed student productivity platform.

The interface should feel:
- Modern
- Minimal
- Friendly
- Intelligent
- Easy to navigate

## 2. Colour Palette

| Name | HEX |
|---|---|
| Background | `#191923` |
| Surface | `#242331` |
| Elevated | `#302D40` |
| Primary Purple | `#B994F4` |
| Secondary Purple | `#9278BC` |
| Success Green | `#79C98B` |
| Warm Accent | `#E6A18B` |
| Primary Text | `#F5F1FA` |
| Secondary Text | `#BDB5CC` |

## 3. Typography

Primary Font: Inter

| Element | Size | Weight | Line Height | Letter Spacing | Colour |
|---|---:|---|---:|---:|---|
| Main Heading | 32px | Bold | 150% | -1.1% | `#F5F1FA` |
| Section Heading | 20px | Semi Bold | 130% | 0% | `#F5F1FA` |
| Card Heading | 16px | Semi Bold | 130% | 0% | `#F5F1FA` |
| Body Text | 14px | Regular | 150% | 0% | `#BDB5CC` |
| Small Labels | 12px | Medium | 130% | 0% | `#BDB5CC` |

## 4. Design Principles

- Consistent spacing
- Rounded cards and components
- Clear visual hierarchy
- Reusable components
- Accessible colour contrast
- Responsive layouts
- Consistent visual language

## 5. Design Status

- [x] Colour palette in Figma
- [x] Typography in Figma
- [x] Auto Layout practice
- [x] Focus Card component
- [x] Priority Badge component
- [x] Priority Badge variants (High and Normal)
- [ ] Integrate Priority Badge into Focus Card
- [ ] Dashboard design
- [ ] Remaining application screens

## 6. Components and Variants

### Focus Card
- Reusable main component created.
- Built using Auto Layout.
- Contains study focus, subject, session, duration, priority badge and progress bar.
- Component instances have been tested.

### Priority Badge
- Independent reusable component created.
- Component property: `Priority`.

Variants:

| Variant | Background | Text |
|---|---|---|
| High | `#302D40` | `#B994F4` |
| Normal | `#3A3945` | `#BDB5CC` |

### Component Behaviour
- Priority badges communicate subject or task priority.
- Progress bars communicate study progress independently of priority.
- Critical deadlines and completed states will be designed separately.
- Priority Badge integration into Focus Card is pending.

## 7. Current Design Stage

The current Figma work focuses on establishing the design foundation and reusable components before beginning the full dashboard implementation.

The approved dashboard reference image remains the visual source of truth for Wallee.