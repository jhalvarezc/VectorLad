## 2024-06-14 - Interactive Icon Components and Form Labels
**Learning:** Found multiple unlabelled icon buttons and dynamically mapped inputs without clear ID references.
**Action:** Always map inputs directly with htmlFor/id. Wrap SVGs in buttons with aria-hidden=true and add localized text tooltips and ARIA labels for context.

## 2025-02-28 - Interactive Cards with Nested Actions
**Learning:** Having an `onClick` on a `<div role="button">` or simply a `<div>` that contains other interactive elements like `<button>` inside it violates ARIA nesting rules and makes keyboard navigation difficult for screen readers, hiding inner actions.
**Action:** Use the 'layered button' pattern: assign `role="group"` to the parent container, use an absolutely-positioned transparent `<button>` overlay for the card's primary action, apply `pointer-events-none` to inner decorative elements to prevent click interception, and place nested actions on top with a higher z-index, `stopPropagation()`, and specific `aria-label`s. Ensure hover-revealed nested elements include `focus-visible:opacity-100` and focus rings for keyboard users.
