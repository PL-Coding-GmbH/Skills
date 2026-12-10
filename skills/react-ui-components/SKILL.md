---
name: react-ui-components
description: |
  Building React UI components for SPAs styled with Tailwind CSS v4 and a token-based design system in core/ui that mirrors the design file (for example Figma) - design variable names as theme tokens, design text styles as type utilities, custom breakpoint variants, shadcn/ui components copied in and restyled on Radix primitives, the cn helper and cva variants, prop design (className passthrough, native prop spreading, ref as a prop), icons exported from the design as SVG components, the Icon and IconButton wrappers, slots through children and asChild, theme tokens instead of raw colors or dark: variants, light and dark following the system, user-facing text through react-i18next (namespaces, typed keys, plurals, interpolation, date and number formatting), accessibility basics, and dev-only previews for every design system component. Use this skill whenever writing or changing a component that is not a Root/Screen (buttons, cards, list items, inputs, dialogs, menus, toolbars), adding a design system component, adding an icon, styling with Tailwind, adding translations, or reviewing accessibility. For Root/Screen components, see react-presentation-mvi. Trigger on phrases like "create a component", "Figma component", "design system", "SVG", "button", "card", "dialog", "input", "text field", "dropdown", "menu", "shadcn", "Radix", "Tailwind", "className", "cn", "cva", "variant", "icon", "IconButton", "theme", "color", "dark mode", "token", "translation", "i18n", "t(", "useTranslation", "plural", "format date", "aria-label", "accessibility", "a11y", or "preview".
---

# React UI Components

## Scope

This skill covers every component that is not a page-level Root or Screen: design system components in `src/core/ui/` and feature components in `src/features/<feature>/components/`.

- Every component in the design file's component library lives in `core/ui`, including the ones only one feature uses. They take plain props (strings, numbers, colors), never domain types, so `core` never imports a feature.
- A feature component that isn't in the component library lives in that feature. It moves to `core/ui` when a second feature needs it. It then loses every feature-specific word: all text comes in through props.

---

## The Design Is the Source of Truth

How the UI looks and behaves comes from the design file: layout, spacing, colors, type, components, states, copy and responsive behavior.

- **Never invent UI.** If a screen, state or component you need isn't designed (an error state, an empty state, an offline banner), stop and ask. List the missing states.
- **If the design tool can't be read** (an MCP call fails, times out or returns nothing), stop and say which call failed for which node. Don't build from memory, from a similar screen, from library defaults or from a guess.
- Read components and frames with the design tool's API or MCP (for Figma: `get_metadata` to find frames, `get_design_context` and `get_screenshot` per frame, `get_variable_defs` for tokens). Generated markup is a reference. Map it to `core/ui` components and token classes. Never paste raw hex values, pixel values or absolute positioning from it.
- Look at every size of a screen before building it. Follow annotations on frames.
- If the design conflicts with the API contract, ask. Don't pick one.

---

## The Design System (`core/ui`)

`core/ui` is the code version of the design file's component library and foundations (tokens). A component's variants, sizes, states and slots are the ones in the design, no more and no fewer.

`core/ui` is the only place that imports Radix (for example through the unified `radix-ui` package: `import { Dialog } from 'radix-ui'`). Features import from `@/core/ui`, which lint enforces for both `radix-ui` and `@radix-ui/*` (see **react-project-structure**).

### From the design to `core/ui`

1. Find the component in the design's library and read it with the design tool. If that fails, stop and report it.
2. Build it as described below, with the variants the design defines.
3. Add a preview section (see [Previews](#previews)).

### shadcn/ui as the base

shadcn/ui components are copied into the project, not installed as a package. They give Radix behavior (focus handling, keyboard support, ARIA) and a component structure. Their look is replaced with the project's tokens.

To add one:

1. Generate it with the shadcn CLI (or copy it from the docs) into `src/core/ui/`.
2. Replace every shadcn color and radius class (`bg-primary`, `text-muted-foreground`, `rounded-md` from their scale) with the project's token classes.
3. Rename the file to PascalCase and switch to named exports, `type` and the prop conventions below.
4. Remove variants the design's component doesn't have, and add the ones it has.
5. Add a preview section.

The library is the starting point for behavior, not for the visual design.

### `cn` and variants

`cn` (in `core/ui`) is `clsx` plus `tailwind-merge`. When the theme adds custom utilities (type styles, named sizes, radii, shadows), extend `tailwind-merge` so it knows which class group each belongs to. Otherwise `cn('type-body', 'text-text-muted')` may drop a class it shouldn't, or keep two conflicting ones.

```tsx
const buttonVariants = cva(
  'inline-flex min-w-0 items-center justify-center gap-2 rounded-control whitespace-nowrap outline-none focus-visible:shadow-focus disabled:opacity-50',
  {
    variants: {
      variant: {
        primary: 'bg-accent text-text-on-accent hover:bg-accent-hover',
        secondary: 'border border-border-strong bg-background-surface text-text-primary',
        danger: 'bg-danger text-text-on-danger',
      },
      size: {
        small: 'min-h-control-sm px-3 type-label',
        medium: 'min-h-control-md px-4 type-label',
      },
    },
    defaultVariants: { variant: 'primary', size: 'medium' },
  },
)
```

- Variants use `cva`, as shadcn does. Variant values are the design's variant names in camelCase ("Danger ghost" → `dangerGhost`). The prop is `variant`, not `style`, because `style` is the React style prop.
- If the design has separate touch-size variants, prefer applying them through a breakpoint variant (`phone:`) over a prop, so screens don't have to pick.
- States the design doesn't draw (hover, keyboard focus) come from existing tokens by a rule written down once for the whole design system. Don't invent a new color for them. If there is no rule yet, ask.

---

## Styling with Tokens

- **Colors, radii, spacing, breakpoints and type styles come only from the theme.** Replace Tailwind's default palette and scales in the theme, so `bg-blue-500` produces no CSS and can't sneak in.
- **No raw values.** No hex colors in components, no arbitrary values like `bg-[#fff]` or `p-[13px]`. Arbitrary values can't be blocked by lint, so review catches them. The exception is a value the design draws without a variable, taken from that node.
- **No `dark:` variants.** Each token class points at a CSS variable, and the theme swaps the variable values under `prefers-color-scheme: dark` (or under a theme class, if the app has a theme switch). `bg-background-surface` is then correct in both themes.
- The theme lives in `core/ui` (for example `src/core/ui/theme/`). Read values from the design tool's variables, never from screenshots.

### Token names come from the design

Every design variable and style becomes exactly one theme token, named after it. A simple, mechanical rule keeps the mapping obvious: `/` becomes `-`, and a trailing `/default` is dropped. There is no token without a design variable.

| Design variable | Theme variable | Example class |
|---|---|---|
| `background/surface` | `--color-background-surface` | `bg-background-surface` |
| `text/muted` | `--color-text-muted` | `text-text-muted` |
| `border/default` | `--color-border` | `border-border` |
| `accent/default`, `accent/hover` | `--color-accent`, `--color-accent-hover` | `bg-accent`, `hover:bg-accent-hover` |
| `space/12` | `--spacing-12` | `p-12`, `gap-12` |
| `radius/6` | `--radius-6` | `rounded-6` |
| `height/control-md` | `--spacing-control-md` | `min-h-control-md` |
| Effect style `Shadow/Popover` | `--shadow-popover` | `shadow-popover` |

- Light and dark values swap through private variables under the color-scheme media query. Components only use the public token classes.
- If spacing tokens are named after their pixel value (`p-12` is 12 px), only the design's steps exist. Removing Tailwind's scale also removes `0`, so either add a `0` step to the theme or write zero values as arbitrary values. Decide once and document it.
- **Control heights are minimums** (`min-h-control-md`, not `h-control-md`), so controls grow when the user's text is larger. Single-line labels use `truncate` with `min-w-0` on their flex parent instead of wrapping.
- Emit all token variables (`@theme static`), so `var(--color-...)` also works in inline styles.

### Type

- **Raw text styles.** Each design text style becomes one utility named after it (`Sans/14 Medium/140%` → `type-sans-14-medium-140`). Each sets family, size in `rem`, weight, line height, letter spacing and case. Components use the style their design node has.
- **Roles.** If the design defines type roles (page title, body, label, metadata), they become utilities too (`type-page-title`, `type-body`), including their size changes per breakpoint. Screens use the roles.
- Don't combine `text-*` sizes, `font-*` weights or `leading-*` by hand.
- Fonts are self-hosted (for example from Fontsource) and imported once at the entry point.

### Breakpoints

The theme defines the breakpoint variants with the names and values from the design (for example `phone:`, `tablet:`, `desktop:`). These are the only place the numbers appear.

- Remove Tailwind's default `sm:`, `md:`, `lg:` so nobody uses them by accident.
- A variant can combine width and height (a phone in landscape is still a phone) when the design asks for it.
- When JS needs to know the layout, read it from the CSS (a computed style of an element) instead of repeating the numbers in a media query string.
- If the breakpoints are still a proposal, keep them in that one place so they're easy to change.

### Motion

Overlays (dialogs, sheets, menus, popovers, toasts) animate only under `motion-safe:`, with animation tokens in the theme, so they appear without sliding or scaling under reduced motion. Skeleton shimmers are static under reduced motion.

---

## Prop Design

```tsx
type NoteCardProps = {
  note: Note
  isSelected: boolean
  onSelectedChange: (selected: boolean) => void
  className?: string
}
```

- **Props in order:** required data first, then state, then callbacks, then `className`.
- **`className` is for placement.** Every component that renders an element accepts `className` and merges it onto the outer element with `cn`. The parent controls placement and spacing (margin, width, grid position). The component controls its own look.
- **Wrapping a native element:** take `ComponentProps<'button'>` (or the element in question) and spread the rest onto it, so `type`, `aria-*`, `data-*` and event handlers pass through.
- **`ref` is a regular prop** in React 19. No `forwardRef`. Input components must pass `ref` to the `input` so React Hook Form's `register` works.
- **Booleans** read as a state: `isSelected`, `isLoading`. Native names stay native: `disabled`, `required`.
- **Callbacks** are `on<Event>`: `onClick`, `onSelectedChange`. A controlled value is `value` + `onValueChange` (or `open` + `onOpenChange`), matching Radix.
- **Pass the smallest thing the component needs.** A component that shows a title and a date gets `title` and `updatedAt`, or the domain object if it really uses most of it. Never pass a query result object or the whole screen state.

### Local state

Components may hold state that only affects how they look: hover, a menu being open, a tooltip, which tab of a self-contained widget is active. Make it controlled (`open`/`onOpenChange`) only when a parent needs to drive it. Radix components already manage their own open state when uncontrolled.

---

## Icons

```tsx
<Icon icon={PlusIcon} />                                    // default size, hidden from screen readers
<Icon icon={StarIcon} size={20} label={t('notes:favorite')} />
<IconButton icon={TrashIcon} label={t('notes:delete')} size="small" onClick={...} />
```

Icons are SVGs exported from the design. No icon library, unless the design itself uses one.

```tsx
// src/core/ui/icons/TrashIcon.tsx
export function TrashIcon(props: ComponentProps<'svg'>) {
  return (
    <svg viewBox="0 0 16 16" fill="none" stroke="currentColor" strokeLinecap="round" strokeLinejoin="round" {...props}>
      <path d="..." />
    </svg>
  )
}
```

- One file per icon in `src/core/ui/icons/`, named `<Name>Icon.tsx` after the design's icon. Add an icon when a feature first needs it, exported from the design. Never draw or copy an icon from somewhere else.
- Replace every hard-coded fill and stroke color with `currentColor`. Keep the `viewBox` from the export, remove fixed `width` and `height`.
- Icons are rendered through `Icon` or `IconButton` from `core/ui`, which limit size to the sizes the design uses. Never render an icon component directly.
- An icon next to visible text has no label and is hidden from assistive technology.
- An icon-only button requires `label`. `IconButton` makes it a required prop, so a missing label is a type error.
- Icon color follows the text color (`currentColor`). Set color on the parent with a token class.

---

## Slots

- `children` is the main slot.
- Named slots are `ReactNode` props: `leading`, `trailing`, `actions`.
- To render a design system component as another element, use Radix's `asChild` (`<Button asChild><Link to="/notes">...</Link></Button>`). That keeps the link a real link with button styling.

---

## Text and Translations

All user-facing text comes from translation files through react-i18next, even when the app ships one language. Text only shown on the dev-only preview page is exempt. The copy in the design is the source for the default language's strings.

```tsx
const { t } = useTranslation('notes')

<h2>{t('list.title')}</h2>
<p>{t('list.count', { count: notes.length })}</p>
<p>{t('list.updated', { date: note.updatedAt })}</p>
```

```json
{
  "list": {
    "title": "Notes",
    "count_one": "{{count}} note",
    "count_other": "{{count}} notes",
    "updated": "Updated {{date, datetime(dateStyle: medium)}}"
  }
}
```

- **One namespace per feature**, named after the feature, plus a shared `common` namespace. A feature adds its JSON together with the feature.
- **Keys are typed.** The i18next type declaration is derived from the default language's resources, so a key that doesn't exist is a type error.
- **No concatenation.** `t('a') + name + t('b')` breaks in languages with a different word order. Use interpolation.
- **Plurals** use `count` and `_one` / `_other` suffixes. Other languages add the forms they need (`_few`, `_many`).
- **Dates and numbers** are formatted with i18next's built-in formatters (`datetime`, `number`, `relativetime`, `list`), which use `Intl` and the active language. Outside `t`, use `Intl.DateTimeFormat(i18n.resolvedLanguage, ...)`. Never format with a fixed locale or by hand.
- **`core/ui` components don't call `t`.** Every visible or accessible string comes in as a prop, including generic words like a dialog's close label. Labels for icon-only controls are required props, so a missing one is a type error.
- **Schema messages are translation keys.** Zod error messages in form schemas are keys like `'notes:form.titleRequired'`. A `useTranslatedError()` hook in `core/i18n` turns them into text. It's the one place that translates a key that isn't known at compile time.
- Rich text with markup in a translation uses the `Trans` component, never `dangerouslySetInnerHTML`.

---

## Accessibility

- Every interactive element has an accessible name: visible text, a `<label>`, or `aria-label` for icon-only controls.
- Inputs have a visible `<label>` connected with `htmlFor` and `useId`. Error text is linked with `aria-describedby` and the input gets `aria-invalid`.
- Focus is always visible. Never remove the focus outline without a `focus-visible:` replacement.
- Use Radix-based components for dialogs, menus, popovers, tabs and tooltips. Don't hand-build them.
- Don't use color alone to convey state. Add an icon or text.
- Disabled buttons that should still explain themselves use `aria-disabled` and a tooltip instead of `disabled`.
- Raise accessibility gaps in the design (a contrast problem, an action only reachable by drag) instead of silently working around them.

---

## Previews

Every `core/ui` component has a section on a dev-only design system preview page. It shows each variant, each size and each meaningful state: default, disabled, loading, with an error, with long text that has to wrap or truncate, and with and without optional slots.

- The preview page is a second Vite HTML entry (for example `preview.html`) that the production build doesn't include. Order its sections like the design's component library, plus a foundations section for tokens. It shows the active OS theme, so check both.
- Feature components and Screens don't get previews. Their component tests cover their states (see **react-integration-testing**).

---

## Checklist: Building a Component

- [ ] Lives in `core/ui` if it's in the design's component library or a second feature needs it, otherwise in the feature
- [ ] Read from the design tool, with exactly the variants, sizes and states the design defines. Stopped and asked if the design couldn't be read or a state is missing
- [ ] Design system components start from shadcn/Radix and are restyled with tokens
- [ ] Only token classes named after design variables, no raw colors, no `dark:`, arbitrary values only for design values without a variable
- [ ] Control heights as `min-h-*`, single-line labels truncate
- [ ] Accepts `className` merged with `cn` on the outer element, spreads native props where it wraps an element
- [ ] Variants with `cva`, named after the design's variants
- [ ] Icons exported from the design, `currentColor`, rendered through `Icon`/`IconButton`, icon-only buttons have a label
- [ ] All text from translation files, plurals and formatting through i18next
- [ ] Accessible name, label, visible focus, keyboard support
- [ ] `core/ui` components have a preview section covering every variant and state
