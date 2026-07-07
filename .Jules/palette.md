## 2024-06-14 - Interactive Icon Components and Form Labels
**Learning:** Found multiple unlabelled icon buttons and dynamically mapped inputs without clear ID references.
**Action:** Always map inputs directly with htmlFor/id. Wrap SVGs in buttons with aria-hidden=true and add localized text tooltips and ARIA labels for context.
## 2024-05-15 - Interactive Cards with Nested Actions
**Learning:** Having an `onClick` on a main `div` wrapper that contains nested interactive buttons breaks ARIA rules and makes it difficult for keyboard users to interact.
**Action:** Use the "Layered Button Pattern": Set `role="group"` on the container. Place an `absolute inset-0 bg-transparent` `<button>` for the primary card action. Place nested actions (like delete) on top with `z-10` and `e.stopPropagation()`. Apply `pointer-events-none` to decorative inner items.
