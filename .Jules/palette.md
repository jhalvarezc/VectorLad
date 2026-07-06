## 2024-06-14 - Interactive Icon Components and Form Labels
**Learning:** Found multiple unlabelled icon buttons and dynamically mapped inputs without clear ID references.
**Action:** Always map inputs directly with htmlFor/id. Wrap SVGs in buttons with aria-hidden=true and add localized text tooltips and ARIA labels for context.

## 2024-10-24 - Interactive Cards and Hover-Revealed Elements
**Learning:** Adding onClick to a generic <div> container breaks keyboard navigation, and nested hover-revealed action buttons (like delete) remain invisible and unusable for keyboard users if they lack focus states.
**Action:** Use the 'layered button' pattern: assign role="group" to the parent, use an absolutely positioned bg-transparent <button> for the primary card action, apply pointer-events-none to inner decorative elements, and ensure nested actions have higher z-index, stopPropagation(), and focus-visible:opacity-100 to reveal them on focus.
