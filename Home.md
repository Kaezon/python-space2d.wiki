# python-space2d

This project is primarily educational. While this is probably not the most optimal delivery of this concept, I believe that it will be a good opportunity to work with an ECS framework and sharpen my python skills. If the concept pans out, I might try to translate this into a multiplayer HTML5 project and use Python as the backend.

## Vision

For the sake of trying to keep this project manageable I want to keep this project well scoped for an MVP. As such, I would like to try and accomplish the following:

* Create descriptive way of defining celestial objects, whether that's individual bodies or groups such as solar systems
* Route user input to entities using the ECS framework
* Allow the user to navigate the described world and interact with it in some basic ways

## Rendering discussion

One of my primary complications right now is managing blits to the screen. When I created the camera model and introduced the concept of world coordinates, managing dirty rects became much more difficult. I'm concerned that as the number of processors grows, there will be more and more places where the `dirty_rects` list will be modified. Additionally, there will be more than one instance where a Renderable could be added to `dirty_rects`. for performance reasons, I would like to minimize or eliminate duplication of dirty rects. As a specific example, when the camera moves, every rect on screen needs to bee added to `dirty_rects` immediately unless they are locked to the camera or are otherwise static (e.g. UI elements). Furthermore, I think this may require prioritizing at least one Processor to make sure dirty rects are collected before any more processing is done.

**Events which may invalidate drawn rects:**
- Camera movement
- Camera zoom
- Renderable movement

**Possible approaches:**
- Individual processors add Renderable rects to `dirty_rects` (not preferred)
- Processors flag Renderables as invalid and `RenderProcessor` handles updates
  - Would require tracking the original position somewhere
  - Create an `Renderable.invalidate()` method