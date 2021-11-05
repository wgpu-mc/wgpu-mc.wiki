# Welcome to the wgpu-mc wiki!

### I'm writing this to give a bit of an explanation to how the project works so that it's easier for potential contributors to get a handle on how the whole project is laid out.

### There are two parts that make up the wgpu-mc mod, **the Rust part**, and **the Fabric part**.

## The Fabric Part

This is the part of the mod that interfaces with Minecraft itself to hook into the wgpu-mc renderer, (the Rust part, but I'll just call it the renderer from now on) using the Java Native Interface.
Quite a bit of stuff happens here, but the high-level overview is:

* Disable Blaze3D and any code that calls or initializes LWJGL (this part is somewhat messy)
* Hook into the important sections of the game and re-implement any missing core functionality to the game that was disabled by the first step.
* Call the renderer actively for things such as GUI rendering
* Upload chunks and other game state data to the renderer whenever necessary

## The Rust Part (the renderer)

This is composed of three crates, the renderer, the JNI interface, and the demo (which is used for testing the renderer independent to Minecraft). The two important ones are the renderer (wgpu-mc crate) and the JNI interface (wgpu-mc-jni).

The renderer uses the wgpu library (currently version 0.11) to do GPU stuff. It's also where certain important data types are implemented in Rust, such as datapack deserialization (to get block model information), block models mesh creation, and chunks (for VBO baking).