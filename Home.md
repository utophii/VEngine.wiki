# VEngine Wiki

VEngine is an animated particle effect engine for Minecraft servers. It plays visual effects
(spirals, rings, comets, beams, portals) anywhere in the world and lets you author your own
effects as plain YAML files - no Java, no restart, no client mods. Besides particles, effects
can render solid item, block and text models through vanilla display entities.

This wiki is split by audience:

| You are | Read |
|---|---|
| Server owner / admin | [Commands and permissions](https://github.com/utophii/VEngine/wiki/Commands-and-Permissions), [Placeholders](https://github.com/utophii/VEngine/wiki/Placeholders), then [Writing your own effects](https://github.com/utophii/VEngine/wiki/Writing-Effects) and [Display entities](https://github.com/utophii/VEngine/wiki/Display-Entities) |
| Plugin developer | [For developers](https://github.com/utophii/VEngine/wiki/For-Developers) |

## Requirements and installation

- Paper or Spigot **1.21.6 - 26.x**, Java 21+ (26.x servers need Java 25; the jar runs on both)
- Put `VEngine-<version>.jar` into `plugins/`, restart, run `/ve play traveling_comet`
- [PlaceholderAPI](https://modrinth.com/plugin/placeholderapi) is optional. When it is installed, `%vengine_*%`
  placeholders are available - see [Placeholders](https://github.com/utophii/VEngine/wiki/Placeholders)
- The `vengine-api` / `vengine-core` jars on the download page are for developers only
- VEngine sends anonymous usage statistics (number of worlds, plugins and online players) and
  plugin error reports to [FastStats](https://faststats.dev/)

After the first start you get:

```
plugins/VEngine/
├── config.yml        # particle view distance
└── effects/          # one .yml per effect, hot-reloaded by /ve reload
```

## Deeper documentation

- Display entity rendering (`display:` block): [Display Entities](https://github.com/utophii/VEngine/wiki/Display-Entities)
- Formula functions, variables and YAML schema: [Parametric Effects](https://github.com/utophii/VEngine/wiki/Parametric-Effects)
- Kotlin DSL and SPI reference: [Developer Guide](https://github.com/utophii/VEngine/wiki/Developer-Guide)