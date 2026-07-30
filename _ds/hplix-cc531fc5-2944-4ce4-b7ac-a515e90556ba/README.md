# Building with PlatformCore — conventions

## Wrapping (required)

Wrap every tree you render in `DSPreviewProvider` (a bundle export). It composes the app's real context stack: `AppProvider` (react-query + helmet) → `ThemeProvider` (antd v5 ConfigProvider with the design tokens) → `FontIconLoader` (the "font-icons" icon font, inlined) → `AppStyle` (base document CSS: 14px root font, border-box, Inter body font). Without it, components render with default antd theme, no icon glyphs, and hooks that read the query client crash.

```jsx
const { DSPreviewProvider, Button } = window.PlatformCore;
<DSPreviewProvider>…your UI…</DSPreviewProvider>
```

Dark mode / token overrides: wrap with `ThemeProvider` yourself inside `AppProvider`: `<ThemeProvider mode="dark">` (`mode` is `'light' | 'dark'`; `theme` accepts antd token overrides).

## Styling idiom — props, not classes

This DS is CSS-in-JS (styled-components + antd cssinjs). **There is no utility-class vocabulary — do not invent class names.** Components are configured by props; the design language rides prop enums:

- `Button`: `label` (not children), `type: 'default'|'primary'|'text'`, `size: 'small'|'middle'|'large'`, `icon` (font-icon glyph name, e.g. `'utilities'`, `'figma'`, `'audit-schedule'`), `iconColor` (antd color token names like `'blue5'`, `'colorText'`), `iconPosition: 'start'|'end'`, `shape: 'default'|'circle'|'round'`, `danger`, `block`, `width`.
- Form controls (`Input`, `InputNumber`, `TextArea`, `Select`, `TreeSelect`, `DatePicker`, `Checkbox`, `Radio`, `Switch`, `Tree`, `FileUpload`, `InputOTP`): all take `label` and standard antd-style props (`placeholder`, `disabled`, `status: ''|'warning'|'error'`); they optionally accept a react-hook-form `control` — omit it to use them standalone.
- `Typography` is a compound: `Typography.Title`, `Typography.Text`, `Typography.Paragraph`, `Typography.Link` — use it for ALL text instead of raw `h1`/`p`/`a`.
- Your own layout glue: plain `div`s with inline flex/grid styles. Body text inherits Inter from the provider's global styles.

## Modal composition (required pattern)

Never dump content directly into `<Modal>`. Always: a **separate header** (`header={{ title, sub }}`), a **separate footer** (`footer={...}` with the action buttons), and the body **wrapped in its own padded container** — the codebase does this with a styled `Wrapper`; reproduce it with a wrapper div. Header and footer must be visually separated from the body by a divider line (`borderBottom` under the header area is built in when `header` is set; give the footer a top border):

```jsx
const { Modal, Button, Typography } = window.PlatformCore;

<Modal
  open={open}
  width={700}
  header={{ title: 'Invite member', sub: 'Send an invitation by email' }}
  footer={
    <div style={{ display: 'flex', justifyContent: 'flex-end', gap: 8,
                  padding: '12px 24px', borderTop: '1px solid rgba(5,5,5,0.06)' }}>
      <Button label="Cancel" onClick={close} />
      <Button type="primary" label="Invite" />
    </div>
  }
  onCancel={close}
>
  {/* body wrapper — keep 24px horizontal padding, 16px vertical rhythm */}
  <div style={{ padding: '16px 24px', display: 'flex', flexDirection: 'column', gap: 16 }}>
    …form fields / content…
  </div>
</Modal>
```

Rules: footer buttons right-aligned with 8px gap, Cancel before the primary action; body sections spaced with 16px gaps; never let body content touch the modal edges (24px horizontal padding minimum); the divider color is antd's split color `rgba(5,5,5,0.06)`.

## Where the truth lives

- `components/components/<Name>/<Name>.prompt.md` — per-component usage examples (read before first use); `<Name>.d.ts` — the exact prop contract.
- `styles.css` — the stylesheet entry (loads the Inter webfont + base rules). Component visuals come from the JS bundle at runtime, so a missing look means a missing provider, not a missing stylesheet.

## Idiomatic example (verified rendering)

```jsx
const { DSPreviewProvider, Typography, Input, Button } = window.PlatformCore;

<DSPreviewProvider>
  <div style={{ display: 'flex', flexDirection: 'column', gap: 16, width: 360 }}>
    <Typography.Title>Sign in</Typography.Title>
    <Input label="Email" placeholder="you@company.com" />
    <Input label="Password" type="password" placeholder="••••••••" />
    <Button type="primary" label="Continue" block />
  </div>
</DSPreviewProvider>
```

# PlatformCore (employer-frontend-platform-core@1.0.0)

This design system is the published employer-frontend-platform-core React library, bundled as a single
browser global. All 37 components are the real upstream code.

## Where things are

- `_ds_bundle.js` — the whole-DS bundle at the project root; loads every component to `window.PlatformCore`. First line is a `/* @ds-bundle: … */` metadata header.
- `styles.css` — the single stylesheet entry: it `@import`s the tokens, fonts, and component styles (`_ds_bundle.css`). Link this one file.
- `components/<group>/<Name>/<Name>.prompt.md` (example JSX + variants), `<Name>.d.ts` (types), `<Name>.html` (variant grid).
- `tokens/*.css` — CSS custom properties, names verbatim from upstream.
- `fonts/` — `@font-face` files + `fonts.css` (when the package ships fonts).

For a specific component, `read_file("components/<group>/<Name>/<Name>.prompt.md")`.

## Loading

Add these two lines to your page once (React must be on the page first):

```html
<link rel="stylesheet" href="styles.css">
<script src="_ds_bundle.js"></script>
```

Components are then available at `window.PlatformCore.*`. Mount into a dedicated child node (e.g. `<div id="ds-root">`), not the host page's own React root, so the two trees don't collide:

```jsx
const { BoardHeader } = window.PlatformCore;
ReactDOM.createRoot(document.getElementById('ds-root')).render(<BoardHeader />);
```

Wrap the tree in the provider — most components read theme/i18n from context:

```jsx
<DSPreviewProvider>{children}</DSPreviewProvider>
```

## Tokens

0 CSS custom properties from employer-frontend-platform-core. Names are
preserved verbatim from upstream. None detected — this DS may compute styles at runtime (CSS-in-JS).



## Components

### components
- `BoardHeader`
- `Breadcrumb`
- `Button`
- `Checkbox`
- `Collapse`
- `CommentText`
- `CommentThread`
- `CopyText`
- `DataTable`
- `DatePicker`
- `DraggableList`
- `DropdownMenu`
- `Editor`
- `Emoji`
- `EmptyData`
- `FileUpload`
- `FontIcon`
- `Input`
- `InputNumber`
- `InputOTP`
- `MessageError`
- `Modal`
- `PasscodeInputGroup`
- `Popover`
- `Radio`
- `ReactionEmoji`
- `ReactionEmojiPicker`
- `Select`
- `SpinLoading`
- `StackedProgress`
- `Switch`
- `Tag`
- `TextArea`
- `TitleInfo`
- `Tree`
- `TreeSelect`
- `Typography` (compound: `Typography.Text`, `Typography.Paragraph`, `Typography.Title`, `Typography.Link`)
