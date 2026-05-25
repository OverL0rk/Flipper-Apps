# hello_momentum

Skeleton FAP for Momentum Firmware demonstrating the standard app architecture:

- **SceneManager + ViewDispatcher** navigation
- **X-macro pattern** for scene registration (1 line to add a scene)
- **4 view modules**: Submenu, Popup, VariableItemList, Widget
- **FlipperFormat persistence** to SD (`apps_data/hello_momentum/settings.txt`)
- **Notification API** (beep + LED on greeting)

## Build

```bash
ufbt              # compile -> dist/hello_momentum.fap
ufbt launch       # compile + upload to Flipper + launch
ufbt cli          # serial CLI to Flipper
```

## Structure

```
hello_momentum/
├── application.fam              Manifest
├── hello_momentum.h             Public types + storage paths
├── hello_momentum_i.h           App struct + view enum
├── hello_momentum.c             Entry point + alloc/free + persistence
└── scenes/
    ├── hello_momentum_scene_config.h    X-macro definitions (add scenes here)
    ├── hello_momentum_scene.h           Generated enums + handler decls
    ├── hello_momentum_scene.c           Generated handler tables
    ├── hello_momentum_scene_start.c     Submenu (main menu)
    ├── hello_momentum_scene_greet.c     Popup with auto-close + beep + LED
    ├── hello_momentum_scene_counter.c   VariableItemList with save-on-exit
    └── hello_momentum_scene_about.c     Widget info screen
```

## Adding a new scene

1. Add one line to [`scenes/hello_momentum_scene_config.h`](scenes/hello_momentum_scene_config.h):
   ```c
   ADD_SCENE(hello_momentum, settings, Settings)
   ```
2. Create `scenes/hello_momentum_scene_settings.c` with the three required handlers:
   ```c
   void hello_momentum_scene_settings_on_enter(void* context) { ... }
   bool hello_momentum_scene_settings_on_event(void* context, SceneManagerEvent event) { ... }
   void hello_momentum_scene_settings_on_exit(void* context) { ... }
   ```
3. Rebuild. The SceneManager picks up the new scene automatically thanks to the X-macro.

## License

MIT
