## 2024-06-14 - Interactive Icon Components and Form Labels
**Learning:** Found multiple unlabelled icon buttons and dynamically mapped inputs without clear ID references.
**Action:** Always map inputs directly with htmlFor/id. Wrap SVGs in buttons with aria-hidden=true and add localized text tooltips and ARIA labels for context.

## 2024-07-05 - Layered Buttons and Hover-Revealed Actions
**Learning:** Nesting interactive elements (like a delete button) inside a generic container with an `onClick` creates accessibility issues for keyboard users. Furthermore, elements that are only revealed on hover (e.g., via `opacity-0 group-hover:opacity-100`) are invisible to keyboard navigation unless focus styles are explicitly added.
**Action:** Implement the layered button pattern for interactive cards: assign `role="group"` to the parent, use an absolutely positioned `bg-transparent` `<button>` overlay for the primary action, and apply `pointer-events-none` to inner decorative elements. For hover-revealed nested actions (like delete buttons), ensure they have `focus-visible:opacity-100` and clear focus rings so they become visible during keyboard navigation.
