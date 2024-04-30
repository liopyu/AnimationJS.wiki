The `AnimationJS.playerRenderer` Client Script provides a way to directly hook into the player renderer and execute custom rendering logic allowing modification to how player entities are rendered in-game. Here it shadows the client player tick event with the addition of the `.render()` method.

### Example Script

```javascript
AnimationJS.playerRenderer(event => {
    event.render(context => {
        const { renderer, entity, entityYaw, partialTicks, poseStack, buffer, packedLight } = context;
        // Your custom rendering logic goes here
    });
});
```

### Custom Rendering Logic

Inside the `event.render` method, you can implement your custom rendering logic using the provided context.

