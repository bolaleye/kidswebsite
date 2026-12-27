# UI/UX Frontend Rules

General rules for any website or web app. They set the quality bar; each project
supplies its own brand, content and framework.

**How to read this**

- **MUST**: required. Breaking it blocks release.
- **SHOULD**: the default. Break it only for a reason you can write down.
- Tags show where a rule comes from:
  - `[WCAG x.x.x]`: Web Content Accessibility Guidelines 2.2, Level A or AA unless marked AAA
  - `[CWV]`: Google Core Web Vitals
  - `[Platform]`: Apple and Google Material touch guidance
  - `[UXM]`: UX Movement, one author's research-based advice
  - No tag: common professional practice

When rules conflict: accessibility first, then clarity, then speed, then looks.

## 1. Before designing

1. Every page MUST have one main goal, written in one sentence.
2. Content SHOULD be real, or realistic, before layout is final. No lorem ipsum in reviews.
3. Design SHOULD start at the smallest screen and expand.
4. Use familiar patterns. Invent a new one only if it clearly beats the standard one.

## 2. Layout and spacing

1. Content MUST work at 320px wide without sideways scrolling, except things like data tables and maps. `[WCAG 1.4.10]`
2. Test at 360, 768, 1280 and 1920px. Set breakpoints where the content breaks, not by device name.
3. Spacing SHOULD come from one scale: 4, 8, 12, 16, 24, 32, 48, 64, 96px.
4. Space inside a group SHOULD be smaller than the space between groups.
5. The most important content SHOULD sit near the top left in left-to-right languages, mirrored for right-to-left. `[UXM]`
6. Body text SHOULD run 45 to 75 characters per line.

## 3. Typography

1. Body text SHOULD be at least 16px, with line height around 1.5.
2. Text MUST survive 200% zoom and increased text spacing without being cut off. `[WCAG 1.4.4, 1.4.12]`
3. Use `rem` for font sizes so browser settings are respected.
4. Use no more than two font families and one defined size scale.
5. Create hierarchy with size and weight before colour. `[UXM]`
6. Headings MUST follow a logical order in the HTML, with one `h1` per page as the default.
7. Avoid all caps for anything longer than a short label.

## 4. Colour

1. Text contrast MUST be at least 4.5:1, or 3:1 for large text (24px, or about 19px bold). `[WCAG 1.4.3]`
2. Controls, their states and meaningful icons MUST be at least 3:1 against what surrounds them. `[WCAG 1.4.11]`
3. Colour MUST NOT be the only way to show meaning. Add text, an icon or a shape. `[WCAG 1.4.1]`
4. Reserve the accent colour for the main action and key interactive elements. `[UXM]`
5. Use a brand colour on buttons only if it passes contrast and can't be mistaken for an error. `[UXM]`
6. Prefer very dark gray to pure black, and avoid saturated colours over large areas. `[UXM]`
7. Name colours by role (`text`, `surface`, `primary`, `danger`), never by value.
8. If there is a dark mode, check its contrast separately.

## 5. Buttons and links

1. Buttons do things; links go places. Use `<button>` and `<a>` to match.
2. Each view SHOULD have one solid primary button. Secondary buttons are visibly weaker. `[UXM]`
3. Touch targets MUST be at least 24x24px `[WCAG 2.5.8]` and SHOULD be 48x48px `[Platform]`, with at least 8px between them. The tappable area may be larger than the visible icon.
4. Labels SHOULD name the action in sentence case: "Save changes", not "OK" or "Submit".
5. Link text MUST make sense in context, and SHOULD make sense alone. Never "click here". `[WCAG 2.4.4]`
6. In a side-by-side pair, put the primary action on the right, and be consistent. `[UXM]`
7. Every button needs these states: default, hover, focus, pressed, disabled, loading.
8. Block repeat submissions while an action is running.
9. If a button is disabled, explain what is missing. Often it is better to leave it enabled and show the error.

## 6. Forms

1. Ask only for what is needed now. Remove optional fields where possible, and clearly mark any that stay.
2. Every field MUST have a visible label linked to it in code. A placeholder is not a label. `[WCAG 1.3.1, 3.3.2]`
3. Labels SHOULD sit above the input, or inside the field at the top if they stay visible while typing.
4. Use one column by default. Put short related fields, such as expiry and CVC, side by side.
5. Set the correct `type`, `inputmode` and `autocomplete`. `[WCAG 1.3.5]`
6. Validate on submit. After an error appears, recheck that field as the user fixes it.
7. Errors MUST be in text, identify the field, and say how to fix it. Place them next to the field. `[WCAG 3.3.1, 3.3.3]`
8. After a failed submit, keep everything the user typed and move focus to the first error or an error summary.
9. Don't ask for the same information twice in one process. `[WCAG 3.3.7]`
10. Allow pasting and password managers on login. `[WCAG 3.3.8]`
11. Pick the right control:

| Need | Use |
|---|---|
| One of 2 to 5 options | Radio buttons |
| One of many options | Select, or a searchable field for long lists |
| Several options | Checkboxes |
| A setting that applies immediately | Switch |

## 7. Navigation

1. The logo SHOULD be on the left and link home. `[UXM]`
2. Navigation MUST stay in the same order across pages. `[WCAG 3.2.3]`
3. Mark the current page with more than colour, and set `aria-current="page"`.
4. On desktop, show the main links. Don't hide them behind a menu icon if they fit.
5. On mobile, frequent destinations SHOULD be within thumb reach. For apps, use a bottom bar with up to 5 items.
6. Provide a "Skip to content" link or equivalent. `[WCAG 2.4.1]`
7. Sticky headers MUST NOT fully cover the focused element. `[WCAG 2.4.11]`
8. The browser Back button MUST work as expected.

## 8. Common components

**Cards**
1. Show only what helps someone decide. Put secondary details last. `[UXM]`
2. Nested corners: inner radius = outer radius minus the padding between them.

**Modals**
1. Use only for short tasks or decisions that need full attention.
2. MUST have a title and a visible close button, keep keyboard focus inside, close with Escape, and return focus when closed.
3. On small screens, use a full-screen view or bottom sheet.

**Carousels**
1. Never put essential content only in a later slide.
2. Any automatic movement lasting over 5 seconds MUST have a pause control. Prefer none. `[WCAG 2.2.2]`
3. Anything done by swiping or dragging MUST also work with a tap or click. `[WCAG 2.5.7]`

**Tables**
1. Align text left and numbers right. Use real `<table>` and `<th>` elements.
2. On mobile, use stacked rows or scrolling inside the table's own container.

**Icons**
1. Label icons unless they are universal, such as search or close.
2. Icon-only buttons MUST have an accessible name. `[WCAG 4.1.2]`

## 9. Feedback and states

1. Every data view MUST have designed loading, empty, error and success states.
2. Respond to every action within about 0.1 seconds, even if the result takes longer.
3. Show a loading indicator after about 1 second. Use real progress for waits over 10 seconds.
4. Match the message to its purpose:

| Message | Use |
|---|---|
| Problem with one field | Inline text |
| Site-wide notice | Banner |
| Brief confirmation | Toast |
| Decision needed before continuing | Modal |

5. Toasts SHOULD stay at least 5 seconds. Never put an important error only in a toast.
6. Prefer Undo to a confirmation. If the action can't be undone, confirm it, name the item, and use a red "Delete [item]" button.
7. Status messages MUST be announced to screen readers. `[WCAG 4.1.3]`

## 10. Motion

1. Motion SHOULD explain a change, not decorate. Aim for 150 to 300ms.
2. Respect `prefers-reduced-motion`.
3. Nothing may flash more than three times per second. `[WCAG 2.3.1]`
4. Animate `transform` and `opacity` where possible, for smoothness.

## 11. Accessibility

1. WCAG 2.2 Level AA is the minimum target.
2. Everything MUST work with a keyboard, in a logical order. `[WCAG 2.1.1, 2.4.3]`
3. Focus MUST always be visible. Never remove the outline without a clear replacement. `[WCAG 2.4.7]`
4. Use semantic HTML first; add ARIA only where HTML falls short.
5. Meaningful images MUST have alt text. Decorative ones get `alt=""`. `[WCAG 1.1.1]`
6. Set the page language and a unique, descriptive title. `[WCAG 3.1.1, 2.4.2]`
7. Videos with sound MUST have captions. `[WCAG 1.2.2]`

## 12. Performance

1. Targets, met by at least 75% of visits `[CWV]`:

| Metric | Measures | Target |
|---|---|---|
| LCP | Main content appears | 2.5s or less |
| INP | Response to interaction | 200ms or less |
| CLS | Unexpected layout movement | 0.1 or less |

2. Set width and height, or an aspect ratio, on images, video and embeds.
3. Serve responsive images in WebP or AVIF. Lazy-load those below the first screen, never the main hero image.
4. Load only the font files in use, with `font-display: swap` or `optional`.
5. Question every third-party script.

## 13. Writing

1. Use plain words, short sentences and the user's vocabulary.
2. Put the important point first.
3. Say the same thing the same way everywhere: don't mix "Remove" and "Delete" for one action.
4. Error messages don't blame, joke or show codes without an explanation.

## 14. Trust and privacy

1. No dark patterns: no pre-ticked consent, fake urgency, hidden costs or hard-to-find cancellation.
2. Rejecting cookies SHOULD be as easy as accepting them.
3. Show the full price before the final step.
4. Explain why sensitive information is needed, next to the field.

## 15. Consistency in code

1. Colours, spacing, type, radius, shadows and motion MUST come from shared design tokens.
2. Reuse a component before creating a new one.
3. Same look means same behaviour, everywhere.

## Release checklist

- [ ] Main goal of each page is obvious within 5 seconds
- [ ] Checked at 320, 360, 768, 1280 and 1920px, and at 200% zoom
- [ ] Completed every main task using only the keyboard
- [ ] Tried main tasks with a screen reader
- [ ] Automated accessibility check passes (automated tools miss many problems)
- [ ] Contrast checked, including hover, focus and dark mode
- [ ] Loading, empty, error and success states reviewed
- [ ] Forms tested with wrong, missing and very long input
- [ ] Tested on a real phone, and in Chrome, Safari and Firefox
- [ ] Core Web Vitals targets met
- [ ] No placeholder text, broken links or console errors

## Project exceptions

Record any SHOULD rule a project breaks.

| Rule | Project | Reason | Date |
|---|---|---|---|
| | | | |

## Sources

- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Core Web Vitals: https://web.dev/articles/vitals
- Touch target size: https://support.google.com/accessibility/android/answer/7101858
- UX Movement: https://uxmovement.com/
