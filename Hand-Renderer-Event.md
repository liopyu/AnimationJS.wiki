The `handRenderer` event is a **client-side** event that fires at the start of each hand's render, before any transforms or rendering occurs. Cancelling the event with `event.cancel()` will prevent that hand from rendering entirely. **For poseStack transformations, use the `armRenderer` event instead**, as transforms applied here occur outside the vanilla push/pop and will not be isolated per hand.

## Syntax
```javascript
AnimationJS.handRenderer(event => {
    const { player, hand, partialTicks, poseStack, combinedLight, buffer, itemInHandRenderer } = event
})
```

## Parameters
The `event` object contains the following properties:
- **`player`** (`Player`): The player whose hand is being rendered.
- **`hand`** (`String`): Which hand is currently being rendered. Either `"MAIN_HAND"` or `"OFF_HAND"`.
- **`partialTicks`** (`float`): The partial tick time used for smooth interpolation.
- **`poseStack`** (`PoseStack`): The matrix stack used for transformations.
- **`combinedLight`** (`int`): The light value at the render location.
- **`buffer`** (`MultiBufferSource`): The buffer used for rendering.
- **`itemInHandRenderer`** (`ItemInHandRenderer`): The renderer for the item in hand.

## Usage Example
```javascript
AnimationJS.handRenderer(event => {
    const { player, hand } = event

    if (hand === "OFF_HAND" && player.offHandItem.id === "minecraft:stick") {
        event.cancel()
    }
})
```

## Notes
- This event runs **on the client only**.
- Use `event.cancel()` to prevent a specific hand from rendering entirely.
- **Do not use this event for poseStack transformations** — use `armRenderer` instead, where transforms are properly isolated inside the vanilla push/pop per hand.
- Avoid performance-heavy operations within this event, as it is called every frame per hand.