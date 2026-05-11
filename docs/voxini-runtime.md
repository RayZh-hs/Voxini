# Voxini Runtime

Voxini Runtime is a fast, lightweight runtime that executes Voxini graphs and produces results. It is written in Rust and is optimized for speed.

In the runtime, voxini graphs are first compiled into Mun, which also powers user expressions and manual scripting. Mun is then executed to produce the final results.

Voxini Runtime is designed to be easy to use and integrate into both the Voxini Editor (standalone application) and Voxini Bridge (mod for Minecraft). It provides a seamless experience for users to create and run their Voxini graphs. Voxini Runtime should be globally shared across the editor and bridge, allowing for consistent behavior. Either will spin up an instance if none is running, and that will create a lock in Voxini File System. When shutting down, the instance will release the lock.