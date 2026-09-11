## Commands Reference

The primary interaction with the mod is done through the `/army` command tree.

### Spawning and Management

* `/army spawn <count>`
  Spawns the specified number of bots using the currently configured global difficulty.
* `/army spawn <count> <difficulty>`
  Spawns the specified number of bots using a specific difficulty override (e.g., `noob`, `easy`, `medium`, `hard`, `anubis`, `custom`).
* `/army stop`
  Instantly despawns and removes all active bots from the server.

### AI State Control

* `/army state idle`
  Forces all bots to stop moving and attacking. They will look around but remain stationary.
* `/army state patrol`
  Forces bots to wander around their local area aimlessly without engaging targets.
* `/army state attack`
  Sets the bots to active combat mode. They will seek out and engage valid targets.

### Configuration

* `/army config difficulty <level>`
  Sets the global default difficulty for future `/army spawn <count>` commands.
* `/army config custom ...`
  Provides granular command-line access to custom class distributions, armor materials, and weapon settings. (Note: Using the ModMenu GUI is highly recommended for custom configuration).
