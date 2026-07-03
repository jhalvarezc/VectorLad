## 2024-06-14 - Interactive Icon Components and Form Labels
**Learning:** Found multiple unlabelled icon buttons and dynamically mapped inputs without clear ID references.
**Action:** Always map inputs directly with htmlFor/id. Wrap SVGs in buttons with aria-hidden=true and add localized text tooltips and ARIA labels for context.

## 2024-06-14 - Interactive Cards and Layered Button Pattern
**Learning:** Cards with nested interactive elements (like a delete button inside a clickable card) cause ARIA rule violations when using a simple `<div onClick={...} />`. The hover actions also lack focus states, hiding them from keyboard users.
**Action:** Implement the "layered button" pattern: assign `role="group"` to the parent container, use an absolutely-positioned transparent `<button>` overlay for the card's primary action, apply `pointer-events-none` to inner decorative elements to prevent click interception, and place nested actions on top with a higher z-index and `stopPropagation()`. Ensure hover-revealed elements include `focus-visible:opacity-100` and focus rings.
