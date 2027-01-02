# 8 engineering and game dev techniques

Source: [post by Wojak Codes (@wojakcodes)](https://x.com/wojakcodes/status/2139006227896291672), 1 Jan 2027. Aimed at turning browser demos into playable games.

Condensed, in different wording. The "Prompt" lines are our own suggestions.

## 1. Object pooling
Reuse objects to avoid frame spikes.
- Create the pool at start, take from it and return to it.
- Reset all state on return.
- Avoid: spawning with old position or velocity.

**Prompt:** Pool my bullets and particles, with a full reset on return.

## 2. Fixed timestep
Run physics at a constant rate.
- Add each frame's delta to an accumulator.
- Step physics in fixed 16 ms slices while there is enough.
- Interpolate between the last two states when drawing.
- Avoid: raw delta time in physics, which changes jump height with frame rate.

**Prompt:** Move physics to a fixed timestep with interpolation and show jump height matches at 30 and 144 fps.

## 3. Screen shake
- Trigger on impact, scaled by force.
- Offset the camera for 100 to 300 ms.
- Decay exponentially.
- Avoid: constant or long shake.

**Prompt:** Add decaying shake with strength and duration by hit force, plus an off switch.

## 4. Smooth camera follow
- Aim slightly ahead of the player.
- Lerp towards the target with a factor around 0.1.
- Add a dead zone for small movements.
- Avoid: a factor that leaves it feeling laggy or stiff. The card blames too high a value, but in the usual code a low factor lags and a high one snaps.

**Prompt:** Add a follow camera with look-ahead and dead zone, independent of frame rate.

## 5. Spatial partitioning
Only test collisions with nearby objects.
- Use a grid or spatial hash.
- Insert objects into every cell they overlap.
- Check the same and neighbouring cells.
- Avoid: not updating cells when things move.

**Prompt:** Add a spatial hash for collisions and compare frame time with 1,000 objects.

## 6. Character state machine
- Define states such as idle, run, jump and attack.
- Allow only certain transitions.
- Keep each state's logic inside it.
- Avoid: one giant update function.

**Prompt:** Refactor my character into a state machine and list the allowed transitions.

## 7. Predictive aiming
Aim where the target will be.
- Measure its velocity.
- Work out the projectile's travel time to the predicted point.
- Aim there.
- Avoid: ignoring acceleration or changing speed.

**Prompt:** Make turrets lead moving targets, with an accuracy setting so they can miss.

## 8. Sound variation
- Randomise pitch between 0.9 and 1.1 on each play.
- Optionally vary volume.
- Reuse the same file.
- Avoid: so much variation that the sound is unrecognisable.

**Prompt:** Add pitch and volume variation to footsteps and shots, with ranges in config.
