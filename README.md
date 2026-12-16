# Roselume

A lightweight, zero-tick Minecraft NeoForge 1.21.1 mod that automatically equips a torch or lantern from your inventory into your empty offhand when you step into darkness, and puts it back when you return to the light.

## Features in 1.0.1
* **Zero-Tick Architecture**: No `LevelTickEvent` or `PlayerTickEvent` scanners. Uses event-driven triggers (chunk section changes, nearby block breaks/places, equipment swaps, item pickups, night vision changes) paired with a pause-aware asynchronous day/night check for 0.00 ms idle server impact.
* **Smart Darkness & Night Detection**: Evaluates light levels at eye height and detects both unlit caves/interiors and outdoor nightfall, automatically pausing when Night Vision is active or when you are in Creative/Spectator mode.
* **Non-Intrusive Offhand Handling**: Never overwrites shields, totems, food, or tools already in your offhand, and never places blocks into the world. Ideal for shader packs and dynamic lighting mods.
* **Block Accidental Offhand Placement**: Prevents placing torches or lanterns from your offhand (`preventOffhandPlacement = true` by default) so your offhand works purely as a handheld flashlight without blocking chest/door interactions.
* **Auto-Return to Inventory**: Automatically stows auto-equipped torches back into your inventory when entering lit areas or at sunrise (configurable via `autoReturnOnLight`), while leaving manually equipped offhand items untouched.
* **Anti-Spam Manual Unequip Cooldown**: Respects your choice if you manually remove or drop a torch from your offhand, applying a configurable cooldown before re-equipping.
* **Flexible Stack, Lantern & Item Whitelist**: Choose between moving the entire stack or a single torch at a time (`moveWholeStack`), toggle lantern support with a single click (`allowLanterns`), and customize the whitelist of allowed light sources.
* **Native Config GUI & Localization**: Full support for NeoForge's native `ConfigurationScreen` and Configured, complete with hover tooltips and full English (`en_us`) and Russian (`ru_ru`) localization.

## License
MIT License - Created by 1accpermonth.