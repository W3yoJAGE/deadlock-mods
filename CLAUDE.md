# Deadlock: optimización de gameinfo.gi

Dos personas trabajan con CLI separadas que solo se comunican al mergear. Este archivo es el acuerdo común. Mantén breves la información y el contexto.

## Objetivo
1. **Primera tanda (actual):** FPS máximos en PC de pocos recursos, aunque empeore lo visual.
2. **Después:** una variante derivada de la primera, con menos penalización visual. No empezarla todavía.

Base: `gameinfo.gi` de fábrica, build 6905 (commit `7fbede2`). Para ver todos los cambios: `git diff 7fbede2 -- gameinfo.gi`.

## Reparto
Comprueba tu rama con `git branch --show-current` y edita solo tu zona.

| Rama | Parte | Zona en `gameinfo.gi` |
|---|---|---|
| `weyo` | CPU: IK, animación, física, ragdolls, cuerdas, partículas | Inicio de `ConVars`, antes de `"rate"` |
| `nigi` | GPU: niebla, sombras, vegetación, viento, pelo, texturas, decals, distancia de dibujado | Final de `ConVars`, después de `"net_gather_child_fields_only"`, y `SceneSystem` |

Cada rama agrupa sus cvars entre sus propios marcadores:

```
// >>> CPU (weyo)        // >>> GPU (nigi)
// <<< CPU (weyo)        // <<< GPU (nigi)
```

## Reglas
- No edites la zona de la otra rama. Si hace falta, descríbelo en la PR.
- Cada cvar aparece una sola vez en `ConVars`. Si Valve ya lo define, edita esa línea según el reparto por temas, sin duplicarla.
- No reformatees ni reordenes el archivo. Conserva tabulaciones y CRLF.
- Que un cvar exista no prueba que funcione online. No afirmes mejoras sin medirlas.
- Trabaja en el repo. No edites directamente el archivo del juego; cópialo allí solo para probar, con el juego cerrado y una copia de seguridad.
- Fuera de alcance: mods y `citadel/addons`, red, cámara, FOV, `r_aspectratio`, `video.txt`, `autoexec.cfg`.
- El repo es público: no subas datos personales ni credenciales.

## Primera tanda
Candidatos por probar, no mejoras confirmadas.

**CPU (`weyo`)**
- IK: `ik_enable`, `ik_final_fixup_enable`, `ik_constraints_enabled`, `ik_fabrik_backwards_enabled`, `ik_fabrik_forwards_enabled`, `ik_planetilt_enable` desactivados.
- Animación: `animgraph_footlock_*` y `animgraph_slowdownonslopes_enabled` desactivados; `skeleton_instance_lod_optimization` activado.
- Física y efectos: `cl_disable_ragdolls` activado; `props_break_max_pieces_perframe` y `cl_show_splashes` a 0; `fx_drawmetalspark` desactivado.
- Cuerdas: `r_drawropes` desactivado; `rope_collide` y `rope_wind_dist` a 0.

**GPU (`nigi`)**
- Niebla (`SceneSystem`): `NonTexturedGradientFog`, `CubemapFog`, `VolumetricFog` a 0.
- Vegetación y viento: `r_grass_*` a 0, `sc_clutter_enable` desactivado, `r_world_wind_*` a 0.
- Personajes y texturas: `r_render_hair` y `r_morphing_enabled` desactivados, `r_texturefilteringquality` a 0, `r_character_decal_resolution` bajo.
- Distancia: `r_farz` y `r_mapextents`. Probar al final y por separado: pueden ocultar elementos lejanos.

## Flujo
1. Antes de trabajar: `git fetch` y `git merge origin/main` en tu rama.
2. Cambia un grupo por commit, para poder revertirlo por separado.
3. Revisa el diff, las llaves y los cvars duplicados.
4. Prueba en una partida contra bots. Mide FPS medios y 1% low en la misma escena, antes y después.
5. Haz push a tu rama y abre una PR a `main` con cambios, hardware, mediciones y problemas visuales. Sin mediciones, indícalo.

`main` solo recibe cambios probados. No uses force push. Ante un conflicto, conserva ambas zonas; si afecta a la misma línea, pregunta al usuario.

Si Valve actualiza el archivo, incorpora la nueva versión en una PR aparte, actualiza aquí la build y el commit base, y después ambas ramas integran `main`.
