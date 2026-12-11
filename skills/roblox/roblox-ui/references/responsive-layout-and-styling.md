# Responsive layout, styling, and interaction

Roblox UI uses GuiObjects under containers such as ScreenGui, SurfaceGui, and BillboardGui. Use ScreenGui for screen-space UI and world-space containers for UI attached to 3D objects.

## Position and size

Use `AnchorPoint` to define the point used by Position and `UDim2` to combine scale and pixel offsets. Prefer constraints when the relationship matters more than fixed size:

- `UIAspectRatioConstraint` preserves aspect ratio.
- `UISizeConstraint` limits minimum and maximum size.
- `UITextSizeConstraint` bounds text size.

## Layout objects

- `UIListLayout` arranges siblings in rows or columns; flex properties can distribute space.
- `UIGridLayout` creates uniform grid cells.
- `UITableLayout` creates table-like rows and columns.
- `UIPageLayout` organizes sibling objects as navigable pages.

Layouts may override or influence child position and size. Do not fight them by continuously assigning child layout properties from scripts.

## Universal Styling

StyleSheets, selectors, tokens, themes, and StyleLinks provide shared visual rules. Tokens act as reusable design variables, and themes can swap coordinated token sets. Style queries can adapt styling to context such as screen size, input type, or accessibility settings.

## Cross-device and accessibility

- Test phones, tablets, desktop aspect ratios, and console navigation.
- Keep essential controls outside platform safe-area insets.
- Make touch targets sufficiently large and separate destructive actions.
- Do not assume a mouse cursor exists.
- Test localization expansion and text wrapping.
- Use readable contrast and do not communicate state through color alone.
- Provide visible focus, selection, loading, failure, and disabled states.
- Use TweenService for intentional transitions; avoid unnecessary continuous animation.

## References

- https://create.roblox.com/docs/ui
- https://create.roblox.com/docs/ui/position-and-size
- https://create.roblox.com/docs/ui/list-flex-layouts
- https://create.roblox.com/docs/ui/styling
- https://create.roblox.com/docs/ui/animation
