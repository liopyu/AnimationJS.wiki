The `armRenderer` event is a **client-side** event that allows transformation of how each individual hand is rendered. Unlike `handRenderer`, this event fires **after** the vanilla `pushPose()` call inside `renderArmWithItem`, meaning transforms are fully isolated per hand and will not affect the other hand's render.

## Syntax
```javascript
AnimationJS.armRenderer(event => {
    const { player, hand, partialTicks, poseStack, combinedLight, buffer, itemInHandRenderer } = event
})
```

## Parameters
The `event` object contains the following properties:
- **`player`** (`Player`): The player whose hand is being rendered.
- **`hand`** (`String`): Which hand is currently being rendered. Either `"MAIN_HAND"` or `"OFF_HAND"`.
- **`partialTicks`** (`float`): The partial tick time used for smooth interpolation.
- **`poseStack`** (`PoseStack`): The matrix stack used for transformations, isolated to this hand.
- **`combinedLight`** (`int`): The light value at the render location.
- **`buffer`** (`MultiBufferSource`): The buffer used for rendering.
- **`itemInHandRenderer`** (`ItemInHandRenderer`): The renderer for the item in hand.

## Usage Example
```javascript
AnimationJS.armRenderer(event => {
    const { poseStack, player, hand } = event

    if (hand === "MAIN_HAND" && player.mainHandItem.id === "minecraft:stick") {
        poseStack.translate(0, 0.5, 0)
    }

    if (hand === "OFF_HAND" && player.offHandItem.id === "minecraft:stick") {
        poseStack.translate(0, 0.5, 0)
    }
})
```

## Notes
- This event runs **on the client only**.
- Transforms applied to `poseStack` are isolated to the current hand due to the vanilla push/pop wrapping `renderArmWithItem` — the other hand is unaffected.
- Use `handRenderer` if you need to cancel a hand render entirely. Use `armRenderer` if you only need to apply transforms.
- Avoid performance-heavy operations within this event, as it is called every frame per hand.