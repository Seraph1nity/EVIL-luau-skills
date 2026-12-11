---
name: roblox-ui
description: "Use for Roblox graphical interfaces involving ScreenGui, SurfaceGui, BillboardGui, layout, constraints, styling, input, animation, accessibility, and responsive cross-device behavior."
---

# roblox-ui

## When to Use

Use for HUDs, menus, inventory, on-screen and in-world UI, responsive layouts, UI styling, animation, input interaction, and accessibility.

## Decision Rules

- On-screen UI logic and presentation normally belong on the client.
- Choose ScreenGui for screen-space UI and SurfaceGui/BillboardGui for world-space UI.
- Prefer layout objects and constraints over manually positioning every child.
- Design for touch, mouse, keyboard, and gamepad.
- Use Universal Styling when shared tokens, themes, and selectors add value.
- Keep authoritative game state on the server; client UI renders and requests actions.
- Hand off remote validation to `roblox-networking`.

## Instructions

1. Define the UI parent, display order, reset behavior, and safe-area needs.
2. Use `AnchorPoint`, scale/offset `UDim2`, constraints, and layouts intentionally.
3. Choose UIListLayout/flex, UIGridLayout, UITableLayout, or UIPageLayout to match the design.
4. Support variable text length, localization, and device aspect ratios.
5. Make focus, selection, and activation clear for each input mode.
6. Disconnect events and destroy transient UI when its owner is removed.
7. Keep network requests and expensive work out of per-frame UI updates.
8. Never treat client UI as secure or authoritative.

## Using References

- `references/responsive-layout-and-styling.md`: layout, constraints, themes, interaction, and accessible UI.

## Checklist

- UI is created on the appropriate runtime side.
- Layout adapts to screen size and input method.
- Text and controls remain usable at small sizes.
- Focus and selection states are visible.
- UI does not own authoritative game state.
