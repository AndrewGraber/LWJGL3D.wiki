GameObjects are the basis of any physical object in the world. They are used for Cameras, Players, Trees, and basically everything else. GameObjects reside inside `Chunks` which are pieces of the world. As long as a GameObject is inside a Chunk, it will be automatically updated and rendered whenever necessary.

Each GameObject has an `update()` and a `render()` method that controls how that specific GameObject should carry out these functions. These functions both receive a single paramater, which is a float "delta" that represents the time since the last update.

**Update**: update() is always called before render() and should be where any backend logic is handled. For example, moving an object, turning it, telling it whether to jump, etc.

**Render**: render() is the method that handles rendering of the object. There should be no code in here that affects the game logic.