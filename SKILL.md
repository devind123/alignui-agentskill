---
name: alignui-design-system
description: >
  AlignUI design system reference for generating UI prototypes, mockups, wireframes, and reviewing designs.
  Use this skill whenever generating any visual output — HTML prototypes, React components, wireframes, or
  screen mockups. Also use when reviewing or critiquing UI screenshots to ensure feedback aligns with
  AlignUI patterns. Trigger on: "prototype", "mockup", "design", "wireframe", "UI", "screen",
  "component", "layout", "redesign", "show me", "what would it look like", or any request to generate
  or review visual interfaces.
---

# AlignUI Design System

AlignUI is a production-ready design system built on Radix UI, Tailwind CSS v3, and TypeScript. Components are source-code based (copy/paste model, not npm packages). All designs and prototypes MUST follow AlignUI's design language, tokens, and component patterns.

**Documentation:** https://alignui.com/docs/v1.2/introduction
**Icon Library:** Remix Icon — https://remixicon.com/
**Radix Primitives:** https://www.radix-ui.com/primitives

---

## Color System

### Primitive Palettes

AlignUI provides 10 color palettes, each with shades from 50-950 plus alpha variants:

| Palette  | Base (500)  | Use Case |
|----------|-------------|----------|
| Gray     | `#7b7b7b`   | Neutral (default) |
| Slate    | `#717784`   | Neutral (alternative) |
| Blue     | `#335cff`   | Primary (default) |
| Orange   | `#fa7319`   | Warning |
| Red      | `#fb3748`   | Error / Destructive |
| Green    | `#1fc16b`   | Success |
| Yellow   | `#f6b51e`   | Away / Caution |
| Purple   | `#7d52f4`   | Feature |
| Sky      | `#47c2ff`   | Verified |
| Pink     | `#fb4ba3`   | Highlighted |
| Teal     | `#22d3bb`   | Stable |

Each palette has alpha transparency variants: `alpha-24`, `alpha-16`, `alpha-10`.

### Semantic Tokens

**ALWAYS use semantic tokens, never raw palette values.**

#### Backgrounds
| Token | Light Mode | Dark Mode | Usage |
|-------|-----------|-----------|-------|
| `bg-white-0` | white | neutral-950 | Primary background |
| `bg-weak-50` | neutral-50 | neutral-900 | Subtle/disabled background |
| `bg-soft-200` | neutral-200 | neutral-700 | Soft background, toggles |
| `bg-sub-300` | neutral-300 | neutral-600 | Sub-level background |
| `bg-surface-800` | neutral-800 | neutral-200 | Surface background |
| `bg-strong-950` | neutral-950 | neutral-0 | Strong/inverted background |

#### Text
| Token | Light Mode | Dark Mode | Usage |
|-------|-----------|-----------|-------|
| `text-strong-950` | neutral-950 | neutral-0 | Primary text, headings |
| `text-sub-600` | neutral-600 | neutral-400 | Secondary/supporting text |
| `text-soft-400` | neutral-400 | neutral-500 | Placeholder, subtle text |
| `text-disabled-300` | neutral-300 | neutral-600 | Disabled text |
| `text-white-0` | neutral-0 | neutral-950 | Inverted text |

#### Strokes / Borders
| Token | Usage |
|-------|-------|
| `stroke-soft-200` | Default borders, dividers |
| `stroke-sub-300` | Subtle emphasis borders |
| `stroke-strong-950` | Strong emphasis borders |
| `stroke-white-0` | Inverted borders |

#### Primary
| Token | Usage |
|-------|-------|
| `primary-base` | Primary actions, links |
| `primary-dark` | Hover state |
| `primary-darker` | Pressed/active state |
| `primary-alpha-10/16/24` | Backgrounds, overlays |

#### Status Colors
Each has `dark`, `base`, `light`, `lighter` variants:
- **information** — Blue-based (info states)
- **warning** — Orange-based (caution)
- **error** — Red-based (errors, destructive)
- **success** — Green-based (confirmations)
- **away** — Yellow-based
- **feature** — Purple-based
- **verified** — Sky-based
- **highlighted** — Pink-based
- **stable** — Teal-based
- **faded** — Neutral-based (muted states)

### Dark Mode
- Add `className='dark'` to root `<html>` element
- All semantic tokens auto-switch — no separate dark definitions needed in components
- Controlled via `next-themes` package

---

## Typography

Font: **Inter** (variable, optical size 14-32, weight 100-900)

### Scale
| Class | Size | Line Height | Weight | Usage |
|-------|------|-------------|--------|-------|
| `text-title-h1` | 3.5rem | 4rem | 500 | Page hero titles |
| `text-title-h2` | 3rem | 3.5rem | 500 | Section titles |
| `text-title-h3` | 2.5rem | 3rem | 500 | Large headings |
| `text-title-h4` | 2rem | 2.5rem | 500 | Medium headings |
| `text-title-h5` | 1.5rem | 2rem | 500 | Small headings |
| `text-title-h6` | 1.25rem | 1.75rem | 500 | Card/dialog titles |
| `text-label-xl` | 1.5rem | 2rem | 500 | Extra large labels |
| `text-label-lg` | 1.125rem | 1.5rem | 500 | Large labels |
| `text-label-md` | 1rem | 1.5rem | 500 | Medium labels |
| `text-label-sm` | .875rem | 1.25rem | 500 | Default button/label text |
| `text-label-xs` | .75rem | 1rem | 500 | Small labels |
| `text-paragraph-lg` | 1.125rem | 1.75rem | 400 | Large body text |
| `text-paragraph-md` | 1rem | 1.5rem | 400 | Default body text |
| `text-paragraph-sm` | .875rem | 1.25rem | 400 | Small body text, descriptions |
| `text-paragraph-xs` | .75rem | 1rem | 400 | Extra small body text |
| `text-subheading-sm` | .875rem | 1.25rem | 500 | Subheadings (0.06em spacing) |
| `text-subheading-xs` | .75rem | 1rem | 500 | Small subheadings (0.04em spacing) |
| `text-subheading-2xs` | .6875rem | .75rem | 500 | Tiny subheadings (0.02em spacing) |

---

## Spacing, Radius & Shadows

### Spacing
Standard Tailwind 4px/8px grid. Common values: `gap-1` (4px), `gap-2` (8px), `gap-3` (12px), `gap-4` (16px), `gap-5` (20px), `p-5` (20px), `p-6` (24px).

### Border Radius
| Class | Value | Usage |
|-------|-------|-------|
| `rounded-lg` | 8px | Small components (buttons sm/xs, inputs sm/xs) |
| `rounded-10` | 10px | Medium components (buttons md, inputs md) |
| `rounded-20` | 20px | Large containers (modals, cards) |
| `rounded-2xl` | 16px | Popovers, elevated surfaces |
| `rounded-3xl` | 24px | Large cards |
| `rounded-full` | 9999px | Avatars, pills, floating indicators |

### Shadows
| Class | Usage |
|-------|-------|
| `shadow-regular-xs` | Subtle elevation (inputs, neutral stroke buttons) |
| `shadow-regular-sm` | Light elevation |
| `shadow-regular-md` | Modals, popovers, elevated cards |
| `shadow-button-primary-focus` | Primary button focus ring |
| `shadow-button-important-focus` | Neutral button focus ring |
| `shadow-button-error-focus` | Error button focus ring |
| `shadow-fancy-buttons-neutral` | Fancy button neutral |
| `shadow-fancy-buttons-primary` | Fancy button primary |
| `shadow-fancy-buttons-error` | Fancy button error |
| `shadow-fancy-buttons-stroke` | Fancy button basic/stroke |
| `shadow-tooltip` | Tooltip elevation |

---

## Component Architecture

### Pattern: Compound Components with Dot Notation

All AlignUI components use a compound component pattern exported with dot notation:

```tsx
import * as Button from '@/components/ui/button';
import * as Input from '@/components/ui/input';
import * as Modal from '@/components/ui/modal';

// Usage
<Button.Root variant="primary" mode="filled" size="medium">
  <Button.Icon as={RiSearchLine} />
  Search
</Button.Root>
```

### Pattern: Variant System (tailwind-variants / tv)

Components define variants using the `tv()` utility from `tailwind-variants`:
- Variants are typed via `VariantProps<typeof componentVariants>`
- Shared props flow to children via `recursiveCloneChildren()`
- Icons use polymorphic `as` prop: `<Component.Icon as={RiIconName} />`
- `asChild` prop (via Radix `Slot`) allows composing with custom elements

### Pattern: Transitions
All interactive components use: `transition duration-200 ease-out`

### Pattern: Disabled State
Universal disabled: `disabled:pointer-events-none disabled:bg-bg-weak-50 disabled:text-text-disabled-300 disabled:ring-transparent`

---

## Component API Reference

### Buttons

#### Button
```tsx
import * as Button from '@/components/ui/button';

// Variants: primary | neutral | error
// Modes: filled | stroke | lighter | ghost
// Sizes: medium (h-10) | small (h-9) | xsmall (h-8) | xxsmall (h-7)

<Button.Root variant="primary" mode="filled" size="medium">
  <Button.Icon as={RiAddLine} />
  Create New
</Button.Root>
```

**Variant + Mode styling:**
- `primary + filled` → `bg-primary-base text-static-white`, hover: `bg-primary-darker`
- `primary + stroke` → `bg-bg-white-0 text-primary-base ring-primary-base`
- `neutral + filled` → `bg-bg-strong-950 text-text-white-0`
- `neutral + stroke` → `bg-bg-white-0 text-text-sub-600 shadow-regular-xs ring-stroke-soft-200`
- `neutral + lighter` → `bg-bg-weak-50 text-text-sub-600`
- `neutral + ghost` → `bg-transparent text-text-sub-600`
- `error + filled` → `bg-error-base text-static-white`

#### FancyButton
Premium gradient buttons with shine effect:
```tsx
import * as FancyButton from '@/components/ui/fancy-button';

// Variants: neutral | primary | destructive | basic
// Sizes: medium | small | xsmall

<FancyButton.Root variant="primary" className="w-full">
  Continue
</FancyButton.Root>
```

#### CompactButton
Icon-only buttons:
```tsx
import * as CompactButton from '@/components/ui/compact-button';
// Variants: stroke | lighter | ghost | white
// Sizes: large | medium | small | xsmall
```

#### LinkButton
Text link buttons:
```tsx
import * as LinkButton from '@/components/ui/link-button';
// Variants: primary | black | gray | error
// Sizes: medium | small
```

### Form Components

#### Input
```tsx
import * as Input from '@/components/ui/input';

// Sizes: medium (h-10) | small (h-9) | xsmall (h-8)
// hasError: boolean

<Input.Root size="medium" hasError={false}>
  <Input.Wrapper>
    <Input.Icon as={RiMailLine} />
    <Input.Input type="email" placeholder="hello@example.com" />
  </Input.Wrapper>
</Input.Root>

// With affix (prefix/suffix sections separated by divider)
<Input.Root>
  <Input.Affix>https://</Input.Affix>
  <Input.Wrapper>
    <Input.Input placeholder="example.com" />
  </Input.Wrapper>
</Input.Root>
```

#### Textarea
```tsx
import * as Textarea from '@/components/ui/textarea';
// Same pattern: Root > Textarea element
// Sizes: medium | small | xsmall
// hasError: boolean
```

#### Select, Checkbox, Radio, Switch, Slider, Label, Hint
All follow the compound pattern. See uploaded context files for exact APIs.

### Overlays

#### Modal
```tsx
import * as Modal from '@/components/ui/modal';

<Modal.Root>
  <Modal.Trigger asChild>
    <Button.Root>Open</Button.Root>
  </Modal.Trigger>
  <Modal.Content>
    <Modal.Header icon={RiSettingsLine} title="Settings" description="Configure your preferences" />
    <Modal.Body>
      {/* Content */}
    </Modal.Body>
    <Modal.Footer>
      <Modal.Close asChild>
        <Button.Root variant="neutral" mode="stroke">Cancel</Button.Root>
      </Modal.Close>
      <Button.Root variant="primary">Save</Button.Root>
    </Modal.Footer>
  </Modal.Content>
</Modal.Root>
```

Modal styling: `rounded-20 bg-bg-white-0 shadow-regular-md`, max-width 400px, overlay with `bg-overlay backdrop-blur-[10px]`.

#### Drawer, Dropdown, Popover, Command Menu
All follow Radix primitives. See uploaded context files for exact APIs.

### Data Display

#### Badge
```tsx
import * as Badge from '@/components/ui/badge';
// Variants: light | filled | stroke
// Colors: gray | blue | orange | red | green | yellow | purple | sky | pink | teal
// Sizes: medium | small
```

#### Tag, StatusBadge, Avatar, AvatarGroup, Divider, ProgressBar, ProgressCircle, Tooltip, Alert, Notification, Toast
All follow compound pattern. See uploaded context files.

### Navigation & Layout

- **Breadcrumb** — `Breadcrumb.Root > Breadcrumb.Item > Breadcrumb.Separator`
- **TabMenuHorizontal / TabMenuVertical** — Radix Tabs-based
- **SegmentedControl** — Radix Tabs with floating indicator
- **Pagination** — `Pagination.Root > Pagination.Item + Pagination.NavButton`
- **HorizontalStepper / VerticalStepper / DotStepper** — Step indicators
- **Accordion** — Radix Accordion-based

### Data Tables
```tsx
import * as Table from '@/components/ui/table';
// Powered by @tanstack/react-table
// Table.Root > Table.Header > Table.Row > Table.Head / Table.Cell
```

---

## Common Layout Patterns

### Card Container
```
flex flex-col gap-5 rounded-3xl bg-bg-white-0 p-6 shadow-regular-xs
```

### Elevated Surface (Popover/Modal)
```
rounded-2xl bg-bg-white-0 p-5 shadow-regular-md ring-1 ring-inset ring-stroke-soft-200
```

### Form Field Group
```tsx
<div className='flex flex-col gap-1'>
  <Label.Root htmlFor='field-id'>Label Text</Label.Root>
  <Input.Root>
    <Input.Wrapper>
      <Input.Input id='field-id' placeholder='Placeholder' />
    </Input.Wrapper>
  </Input.Root>
  <Hint.Root hasError={false}>Helper text</Hint.Root>
</div>
```

### Auth Card
```
flex w-full max-w-[400px] flex-col gap-5 rounded-3xl bg-bg-white-0 p-6 shadow-regular-xs
```
Logo → Title + Description → Social login → Divider → Form fields → Primary CTA → Link text

### Modal Structure
Header (border-b) → Body (p-5) → Footer (border-t, justify-between)

### Section Divider with Text
```tsx
<Divider.Root variant='line-text'>OR</Divider.Root>
```

---

## Available Blocks (Pre-built Compositions)

The design system includes pre-built block patterns across these categories:

| Category | Variants | Description |
|----------|----------|-------------|
| Auth Card | 8 variants | Login, register, reset password, verification |
| Table | 6 variants | Data tables with sorting, filtering, selection |
| Command Menu | 9 variants | Search palettes, quick actions |
| Drawer | 8 variants | Side panels, detail views |
| Filter | 5 variants | Filter bars, dropdowns |
| File Upload | 8 variants | Drag & drop, progress |
| Modal | 7 variants | Confirmations, forms, alerts |
| Datepicker | 5 variants | Date/range selectors |
| Text Input | 5 variants | Complex input compositions |
| Checkbox | 11 variants | Lists, settings groups |
| Radio | 9 variants | Selection groups, card selects |
| Slider | 5 variants | Range inputs with labels |
| Switch | 3 variants | Toggle settings |
| Dropdown | 5 variants | Menu compositions |
| Notification | 4 variants | Alerts, toasts |
| Profile Card | 4 variants | User profiles |
| Rating | 3 variants | Star/score ratings |
| Accordion | 4 variants | Expandable content |
| Breadcrumbs | 4 variants | Navigation paths |
| Tooltip | 4 variants | Contextual info |

## Available Widgets (Dashboard Components)

### Finance
Total balance, credit score, exchange rate, major expenses, cards, subscriptions, quick transfer, transactions, spending summary, saved actions.

### HR
Course progress, current project, daily feedback, work hours, employee rating/spotlight, notes, schedule, status tracker, time off/tracker, training analysis.

### Marketing
Campaign data, conversion rate, geography/map, products, performance, real-time metrics, sales channels, shipping tracking, support analytics, total sales/visitors, user retention, visitor channels, weekly visitors, customer segments, marketing channels, product categories, recent activities.

---

## Full Page Examples Available

- **Authentication:** Login, Register, Reset Password, Verification (OTP)
- **Onboarding:** Multi-step wizard with progress stepper
- **Settings:** Profile, Company, Team, Privacy & Security, Notifications, Integrations, Localization
- **Dashboard layouts:** Sidebar + main content with header

---

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `@radix-ui/*` | Various | Component primitives (dialog, dropdown, select, etc.) |
| `@remixicon/react` | ^4.5.0 | Icon library |
| `tailwind-variants` | ^0.2.1 | Variant system (`tv()`) |
| `tailwind-merge` | ^2.5.4 | Class merging (`cn()`) |
| `clsx` | ^2.1.1 | Conditional classes |
| `@tanstack/react-table` | ^8.20.1 | Data tables |
| `cmdk` | ^1.0.4 | Command menu |
| `react-day-picker` | 8.10.1 | Date picker |
| `framer-motion` | ^11.3.28 | Animations |
| `recharts` | ^2.12.7 | Charts |
| `sonner` | ^1.7.0 | Toast notifications |
| `react-hook-form` | ^7.53.0 | Form handling |
| `zod` | ^3.23.0 | Validation |
| `next-themes` | ^0.4.3 | Dark mode toggle |
| `date-fns` | ^3.6.0 | Date utilities |

---

## Guidelines for Generating Prototypes

1. **Always use AlignUI semantic tokens** — never hardcode colors. Use `bg-bg-white-0`, `text-text-strong-950`, `border-stroke-soft-200`, etc.
2. **Follow compound component patterns** — use `Component.Root > Component.SubPart` dot notation.
3. **Use Inter font** — import via Google Fonts for HTML prototypes.
4. **Use Remix Icons** — import `@remixicon/react` or CDN: `https://cdn.jsdelivr.net/npm/remixicon/fonts/remixicon.css`
5. **Default to light mode** unless the product uses dark mode.
6. **Transitions** — always `duration-200 ease-out` for interactive states.
7. **Disabled states** — `pointer-events-none bg-bg-weak-50 text-text-disabled-300 ring-transparent`
8. **Respect the spacing grid** — use Tailwind spacing utilities consistently.
9. **Use realistic content** — never lorem ipsum. Always real, contextual copy.
10. **Show all states** — default, hover, focus, disabled, error, loading, empty when relevant.
11. **For HTML prototypes without Radix**, recreate the visual appearance using plain HTML/Tailwind that matches AlignUI's rendered output. Apply the same classes and tokens.

### HTML Prototype Boilerplate

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Prototype</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link href="https://cdn.jsdelivr.net/npm/remixicon/fonts/remixicon.css" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            primary: { base: '#335cff', dark: '#1f3bad', darker: '#2547d0', 'alpha-10': '#476cff1a', 'alpha-16': '#476cff29', 'alpha-24': '#476cff3d' },
            bg: { 'strong-950': '#171717', 'surface-800': '#292929', 'sub-300': '#d1d1d1', 'soft-200': '#ebebeb', 'weak-50': '#f7f7f7', 'white-0': '#ffffff' },
            text: { 'strong-950': '#171717', 'sub-600': '#5c5c5c', 'soft-400': '#a3a3a3', 'disabled-300': '#d1d1d1', 'white-0': '#ffffff' },
            stroke: { 'strong-950': '#171717', 'sub-300': '#d1d1d1', 'soft-200': '#ebebeb', 'white-0': '#ffffff' },
            static: { black: '#171717', white: '#ffffff' },
            error: { base: '#fb3748', dark: '#681219', light: '#ffc0c5', lighter: '#ffebec' },
            success: { base: '#1fc16b', dark: '#0b4627', light: '#c2f5da', lighter: '#e0faec' },
            warning: { base: '#fa7319', dark: '#71330a', light: '#ffd9c0', lighter: '#fff3eb' },
            information: { base: '#335cff', dark: '#122368', light: '#c0d5ff', lighter: '#ebf1ff' },
            faded: { dark: '#292929', base: '#7b7b7b', light: '#ebebeb', lighter: '#f5f5f5' },
          },
          fontFamily: { sans: ['Inter', 'sans-serif'] },
          borderRadius: { '10': '0.625rem', '20': '1.25rem' },
          boxShadow: {
            'regular-xs': '0 1px 2px 0 #0a0d1408',
            'regular-md': '0 16px 32px -12px #0e121b1a',
          },
        },
      },
    }
  </script>
  <style>
    * { font-family: 'Inter', sans-serif; }
  </style>
</head>
<body class="bg-bg-weak-50 text-text-strong-950">
  <!-- Prototype content here -->
</body>
</html>
```

### React Prototype Notes
When generating React (.jsx) prototypes for artifact rendering:
- Tailwind core utility classes are available
- Custom AlignUI tokens are NOT available in the artifact sandbox — use inline styles or hardcoded values from the token table above for colors
- Radix UI is NOT available — recreate visual output with plain HTML + Tailwind
- Available libraries: `recharts`, `lucide-react`, `lodash`, `d3`, `three.js`
- Use `useState`/`useReducer` for state, NOT localStorage
