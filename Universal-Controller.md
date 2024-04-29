The Universal Controller in AnimationJS allows you to define custom animations and control their execution based on various conditions and player actions.
With the Universal Controller event, scripters can easily add animation controllers to their server scripts, allowing for dynamic animation triggers based on various player actions. This event is very similar to KubeJS' player tick event.
```javascript
AnimationJS.universalController(event => {})
```

## Available Fields and Methods


### event.startAnimation

- **Description**: Used to trigger animations on player tick.
- **Example Usage**:
  ```javascript
  event.startAnimation("animationjs:waving");
  ```
- **Parameters**:
  - `animationName`: ResourceLocation - The name of the animation specified in the JSON.

### event.startAnimation (with overlap option)

- **Description**: Used to trigger animations on player tick with the option to have animations overlap themselves when played.
- **Example Usage**:
  ```javascript
  event.startAnimation("animationjs:waving", true);
  ```
- **Parameters**:
  - `animationName`: ResourceLocation - The name of the animation specified in the JSON.
  - `canOverlapSelf`: Boolean - Whether the animation can overlap itself if it's already playing.

### event.startAnimation (with extra parameters)

- **Description**: Starts a specified animation for the player with extra parameters.
- **Parameters**:
  - `animationID`: ResourceLocation - The name of the animation to start.
  - `transitionLength`: int - Duration of the transition length in milliseconds.
  - `easeID`: String - ID of the easing function to use for animation easing from the `dev.kosmx.playerAnim.core.util.Ease` class.
  - `firstPersonEnabled`: boolean - Whether the animation should be visible in first-person view.
  - `important`: boolean - Whether the animation is important and should override other animations.
- **Example**:
  ```javascript
  event.startAnimation("animationjs:walk", 3, "LINEAR", true, false);
  ```
### event.startAnimation (with part control/modifiers)

- **Description**: Used to play animations on player tick with customizable animation data.
- **Example Usage**:
  ```javascript
  event.startAnimation("animationjs:smith", 1, "linear", true, false, ["playeranimatorapi:headposboundcamera"], parts => {
    parts.leftArm.setEnabled(false);
  });
  ```
- **Parameters**:
  - `animationID`: ResourceLocation - The name of the animation specified in the JSON.
  - `transitionLength`: int - Duration of the transition length in milliseconds.
  - `easeID`: String - ID of the easing function to use for animation easing from the `dev.kosmx.playerAnim.core.util.Ease` class.
  - `firstPersonEnabled`: boolean - Whether the animation should be visible in first-person view.
  - `important`: boolean - Whether the animation is important and should override other animations.
  - `modifiers`: List<String> - List of modifiers to apply to the animation.
  - `partsConsumer`: Consumer<PlayerParts> - Consumer to modify player parts such as part visibility, rotation, etc.
### event.stopAnimation

- **Description**: Stops a specified animation for the player.
- **Parameters**:
  - `animationID`: ResourceLocation - The name of the animation to stop.
- **Example**:
  ```javascript
  event.stopAnimation("animationjs:walk");
  ```

## Example Server-Script Controller (animations included in mod)

```javascript
AnimationJS.universalController(event => {
    if (!event.player.sprinting) {
	event.stopAnimation("animationjs:aggression");
    }
    if (event.player.sprinting) {
        if (event.player.swingTime > 0) {
            return event.startAnimation("animationjs:aggression", 3, "LINEAR", true, true);
        }
        return event.startAnimation("animationjs:sprint", 3, "LINEAR", true, false);
    } else if (event.player.isMoving() && event.player.swingTime <= 0) {
        return event.startAnimation("animationjs:walk", 3, "LINEAR", true, false);
    }
    if (event.player.swingTime > 0) return event.startAnimation("animationjs:attack", 3, "LINEAR", true, true);
    event.startAnimation("animationjs:idle", 3, "LINEAR", true, false);
});
```

This script demonstrates how to use the Universal Controller to trigger animations based on player actions, such as sprinting, walking, and attacking. Adjust the conditions and animations as needed to customize the behavior according to your preferences.
