# Roselume

A lightweight, zero-tick Minecraft Forge 1.20.1 mod that automatically equips a torch or lantern from your inventory into your empty offhand when you step into darkness, and puts it back when you return to the light.

## Features in 1.0.0
* **Zero-Tick Architecture**: No `LevelTickEvent` or `PlayerTickEvent` scanners. Uses event-driven triggers (chunk section changes, nearby block breaks/places, equipment swaps, item pickups, night vision changes) paired with a pause-aware asynchronous day/night check for 0.00 ms idle server impact.
* **Smart Darkness & Night Detection**: Evaluates light levels at eye height and detects both unlit caves/interiors and outdoor nightfall, automatically pausing when Night Vision is active or when you are in Creative/Spectator mode.
* **Non-Intrusive Offhand Handling**: Never overwrites shields, totems, food, or tools already in your offhand, and never places blocks into the world. Ideal for shader packs and dynamic lighting mods.
* **Auto-Return to Inventory**: Automatically stows auto-equipped torches back into your inventory when entering lit areas or at sunrise (configurable via `autoReturnOnLight`), while leaving manually equipped offhand items untouched.
* **Anti-Spam Manual Unequip Cooldown**: Respects your choice if you manually remove or drop a torch from your offhand, applying a configurable cooldown before re-equipping.
* **Flexible Stack & Item Whitelist**: Choose between moving the entire stack or a single torch at a time (`moveWholeStack`), and customize the whitelist of allowed light sources (vanilla torches, soul torches, redstone torches, lanterns, or modded items).
* **Configured GUI Enhancements**: Smooth inline sliders for numeric thresholds and intervals in Configured, plus full English (`en_us`) and Russian (`ru_ru`) localization.

## License
MIT License - Created by 1accpermonth.
