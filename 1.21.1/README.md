# Cave Dweller (Fabric Port — 1.21.1)

Self-contained Fabric build of Cave Dweller Evolved for **Minecraft 1.21.1**.
Backported from the 1.21.10 port in [`../1.21.10/`](../1.21.10/), with the
GeckoLib renderer/model code based on [`../1.20.1/`](../1.20.1/).

## Requirements

- Minecraft **1.21.1**
- Fabric Loader **0.16.0+**
- Fabric API **0.100.0+1.21.1** or newer (built against 0.116.18+1.21.1)
- GeckoLib **4.5+** (Fabric, built against 4.9.3)
- Java **21+**

## Notable differences from the 1.21.10 port

- GeckoLib 4 instead of 5 (model/animation resources in
  `assets/cave_dweller/geo/` and `assets/cave_dweller/animations/`)
- No entity render states (introduced in 1.21.2)
- Spawn egg uses the classic `SpawnEggItem(type, bg, fg, props)` constructor
  with a model in `models/item/` (no `items/` model definitions before 1.21.4)

## Building from source

```bash
./gradlew build
# Output: build/libs/cave_dweller-1.6.4-fabric-1.21.1.jar
```

GeckoLib is resolved from its maven repository, so no jars need to be placed
in `libs/` for this version. JDK 21 required. Built with fabric-loom and
Mojang official mappings.

## License

MIT, preserved from upstream. See `../LICENSE`.
