# La Madriguera · Private

Pack del servidor **mc.bunnyhop.space** (Minecraft 1.21.1, NeoForge). Lo instala `LaMadriguera-Instalador` (Windows .exe / Mac .dmg / Steam Deck): **baja este repositorio entero en un zip** (mods, también los propios, configuración, paquetes de texturas, opciones y servidor; sin API ni enlaces sueltos), instala la misma versión de NeoForge que el dueño, aplica el perfil elegido e instala y abre **SKlauncher** con el nick del jugador y la RAM del perfil. Subir o borrar un archivo aquí lo pone o lo quita en la próxima instalación.

| Archivo | Qué es |
|---|---|
| `mods/` `config/` `resourcepacks/` | el pack tal cual (se copia a `.minecraft`) |
| `options.txt` `servers.dat` | opciones, idioma y el servidor (solo la primera vez: luego son del jugador) |
| `manifest.json` | versión de Minecraft y de NeoForge |
| `1/` `2/` `3/` `4/` | los perfiles Súper Patata, Patata, Alto y Épico (`perfil.json` + `config/`) |

El instalador pregunta el nick, la RAM, los núcleos y los hilos de tu PC (los rellena solo) y recomienda un perfil: menos de 12 GB o de 4 hilos → **1 Súper Patata**; menos de 14 GB o de 6 hilos → **2 Patata**; menos de 16 GB o de 8 hilos → **3 Alto**; si no → **4 Épico**. Se puede elegir otro. Cambiar de perfil y volver a instalar quita o pone los mods del pack y vuelve a aplicar su configuración (las teclas, el volumen y el idioma no se tocan).

## Comparativa

| | 1 Súper Patata | 2 Patata | 3 Alto | 4 Épico |
|---|---|---|---|---|
| Mods | 80 de 114 | 100 | 106 | 112 |
| Paquetes de texturas | no | sí | sí | sí |
| RAM para el juego | 6 GB | 7 GB | 8 GB | 8 GB |
| Hilos de Sodium | hilos ÷ 4 (1–2) | hilos ÷ 3 (1–3) | hilos ÷ 3 (2–5) | hilos ÷ 2 (2–8) |
| Chunks visibles | 6 | 6 | 8 | 8 |
| Chunks simulados | 5 | 5 | 6 | 6 |
| Gráficos | rápidos | rápidos | detallados | detallados |
| Partículas | mínimas | reducidas | reducidas | reducidas |
| Nubes | no | rápidas | no | no |
| Iluminación suave | no | sí | sí | sí |
| Mezcla de biomas | 0 | 1 | 1 | 1 |
| Mipmaps | 0 | 2 | 3 | 3 |
| Sombras de entidades | no | no | sí | sí |
| Distancia de entidades | 0.5 | 0.75 | 1.0 | 1.0 |
| VSync | no | no | no | no |
| FPS máx. (260 = sin límite) | 60 | 120 | 170 | 170 |
| Prioridad de chunks | 0 | 0 | 0 | 0 |
| Desenfoque de menús | 0 | 0 | 5 | 5 |
| Balanceo de cámara | no | sí | sí | sí |

## Carpeta `1` · Súper Patata

Solo los mods necesarios y los de rendimiento, sin paquetes de texturas; 6 chunks y todo al mínimo.

- `perfil.json`: claves de `options.txt` de la tabla, RAM fija de 6 GB (se pone en el perfil «La Madriguera» de SKlauncher y en el de NeoForge del launcher oficial) e hilos de construcción de chunks de Sodium.
- `config/`: `sodium-options.json`.
- Mods que **no** instala (estéticos u opcionales, solo de cliente):

  - `DiscordPresence-1.6.1-1.21.1-neoforge.jar`
  - `F1CinematicModes-NeoForge-1.21.1-1.1.6.jar`
  - `InventoryParticles-4.0.0+1.21.1+neoforge.jar`
  - `LegendaryTooltips-1.21.1-neoforge-1.5.5.jar`
  - `MossyLib-2.0.0+1.21.1+neoforge.jar`
  - `Prism-1.21.1-neoforge-1.0.11.jar`
  - `Resourcify (1.21.1-neoforge)-1.8.7.jar`
  - `SubtleEffects-neoforge-1.21.1-1.15.3.jar`
  - `block-dithering-1.0.7-1.21.1-neoforge.jar`
  - `diorama-0.7.0-neoforge-1.21.1.jar`
  - `emf_compat_better_combat_neoforge_1.21.1_2.1.2.jar`
  - `emf_compat_core_neoforge_1.21.1_2.4.0.jar`
  - `emf_compat_gliders_neoforge_1.21.1_2.0.1.jar`
  - `entity_model_features-3.3.15-1.21-neoforge.jar`
  - `entity_texture_features-7.2.8-1.21-neoforge.jar`
  - `fzzy_config-0.7.7+fix1+1.21+neoforge.jar`
  - `kotlinforforge-5.12.0-all.jar`
  - `lambdynamiclights-4.8.11+1.21.1.jar`
  - `mru-1.0.41+1.21.1-neoforge.jar`
  - `neoculus-mc1.21.1-1.8.7.jar`
  - `optifinecapes-1.0.1.jar`
  - `packed_packs-neoforge-2.4.0+1.21.1.jar`
  - `polytone-1.21-5.3.8-neoforge.jar`
  - `reactivemusic-neoforge-1.3.5+1.21.1.jar`
  - `skinlayers3d-neoforge-1.11.4-mc1.21.1.jar`
  - `sounds-2.4.22+lts+1.21.1-neoforge.jar`
  - `studious-keybinds-neoforge-1.21.1-1.0.8-beta.1.jar`
  - `teleport_animation-1.21.1-neoforge-21.1.235-1.4.2.jar`
  - `teleport_animation-1.21.1-neoforge-21.1.259-1.4.3.jar`
  - `touch_n_motion_neoforge_1.21.1_1.0.5.jar`
  - `visuality-forge-3.0.0.jar`
  - `waveycapes-neoforge-1.11.3-mc1.21.1.jar`
  - `yet_another_config_lib_v3-3.8.2+1.21.1-neoforge.jar`
  - `zoomify-neoforge-1.5.0.jar`

## Carpeta `2` · Patata

Los mods básicos con todos los paquetes de texturas; 6 chunks y gráficos rápidos.

- `perfil.json`: claves de `options.txt` de la tabla, RAM fija de 7 GB (se pone en el perfil «La Madriguera» de SKlauncher y en el de NeoForge del launcher oficial) e hilos de construcción de chunks de Sodium.
- `config/`: `sodium-options.json`.
- Mods que **no** instala (estéticos u opcionales, solo de cliente):

  - `SubtleEffects-neoforge-1.21.1-1.15.3.jar`
  - `block-dithering-1.0.7-1.21.1-neoforge.jar`
  - `diorama-0.7.0-neoforge-1.21.1.jar`
  - `emf_compat_better_combat_neoforge_1.21.1_2.1.2.jar`
  - `emf_compat_core_neoforge_1.21.1_2.4.0.jar`
  - `emf_compat_gliders_neoforge_1.21.1_2.0.1.jar`
  - `entity_model_features-3.3.15-1.21-neoforge.jar`
  - `entity_texture_features-7.2.8-1.21-neoforge.jar`
  - `lambdynamiclights-4.8.11+1.21.1.jar`
  - `neoculus-mc1.21.1-1.8.7.jar`
  - `teleport_animation-1.21.1-neoforge-21.1.235-1.4.2.jar`
  - `teleport_animation-1.21.1-neoforge-21.1.259-1.4.3.jar`
  - `touch_n_motion_neoforge_1.21.1_1.0.5.jar`
  - `visuality-forge-3.0.0.jar`

## Carpeta `3` · Alto

Todos los mods (menos los de modelos de entidades) y texturas, con los gráficos del cliente del dueño.

- `perfil.json`: claves de `options.txt` de la tabla, RAM fija de 8 GB (se pone en el perfil «La Madriguera» de SKlauncher y en el de NeoForge del launcher oficial) e hilos de construcción de chunks de Sodium.
- `config/`: `sodium-options.json`, `lambdynlights.toml`, `subtle_effects/general.toml`, `subtle_effects/environment.toml`, `subtle_effects/blocks.toml`, `visuality/config.toml`, `skinlayers.json`.
- Mods que **no** instala (estéticos u opcionales, solo de cliente):

  - `emf_compat_better_combat_neoforge_1.21.1_2.1.2.jar`
  - `emf_compat_core_neoforge_1.21.1_2.4.0.jar`
  - `emf_compat_gliders_neoforge_1.21.1_2.0.1.jar`
  - `entity_model_features-3.3.15-1.21-neoforge.jar`
  - `entity_texture_features-7.2.8-1.21-neoforge.jar`
  - `teleport_animation-1.21.1-neoforge-21.1.235-1.4.2.jar`
  - `teleport_animation-1.21.1-neoforge-21.1.259-1.4.3.jar`
  - `touch_n_motion_neoforge_1.21.1_1.0.5.jar`

## Carpeta `4` · Épico

Todo como el cliente del dueño: mods, texturas y todos sus ajustes de gráficos.

- `perfil.json`: claves de `options.txt` de la tabla, RAM fija de 8 GB (se pone en el perfil «La Madriguera» de SKlauncher y en el de NeoForge del launcher oficial) e hilos de construcción de chunks de Sodium.
- `config/`: `sodium-options.json`, `lambdynlights.toml`, `subtle_effects/general.toml`, `subtle_effects/environment.toml`, `subtle_effects/blocks.toml`, `visuality/config.toml`, `skinlayers.json`.
- Mods que **no** instala (estéticos u opcionales, solo de cliente):

  - `teleport_animation-1.21.1-neoforge-21.1.235-1.4.2.jar`
  - `teleport_animation-1.21.1-neoforge-21.1.259-1.4.3.jar`

Los mods de rendimiento (Sodium, Sodium Extra, Reese's Sodium Options, FerriteCore, ModernFix, ImmediatelyFast, Entity Culling, Dynamic FPS) van en los cuatro perfiles. Teclas para los amigos: correr = Ctrl izquierdo, agacharse = Shift izquierdo, sin «alternar» (el dueño las tiene en los botones del ratón).
