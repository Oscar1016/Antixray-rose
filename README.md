# Antixray-rose

**Anti x-ray y anti-wallhack para servidores NeoForge.** Se instala solo en el servidor:
los jugadores no instalan nada y pueden entrar con el cliente vanilla o con sus propios mods.

Los mods de x-ray, los resource packs de x-ray, los buscadores de cuevas, los ESP de cofres y de
entidades y los simuladores de ores por semilla dejan de servir. Los jugadores normales juegan
exactamente como en vanilla y no notan que el mod está instalado.

> **Versión 0.5.0** · Minecraft 1.20.4, 1.21–1.21.11 y 26.1–26.3 · NeoForge · solo servidor

**Descarga oficial:** únicamente en la pestaña *Releases* de este repositorio. Cualquier otra
copia no está autorizada.

---

## Qué protege

| Trampa | Resultado |
|---|---|
| Mods de x-ray (Advanced XRay, XrayMod, clientes de hacks) | Solo ven lo que el jugador podría ver de verdad. La roca enterrada aparece como un muro de ores falsos. |
| Resource packs de x-ray | La piedra transparente solo deja ver ores falsos. |
| Buscadores de cuevas ("relieve"), resaltado de lava | Las cuevas que el jugador no ve no aparecen. |
| ESP de cofres y bases | Cofres, barriles, shulkers, hornos, carteles, camas… no llegan al cliente hasta que el jugador los ve. |
| ESP de entidades / wallhack | Jugadores, mobs, objetos, marcos y vagonetas detrás de paredes no se envían al cliente. Lo que vanilla ya enseña, como los nombres a través de paredes, se mantiene igual. |
| Sondear bloques a través de paredes | El servidor ya no revela qué hay detrás. |
| Predicción de ores por semilla (Ore Sim, seed x-ray) | Los ores de los chunks nuevos no coinciden con la semilla. |
| Terreno lejano de otros mods (Distant Horizons en el servidor, LOD Server Support, Voxy) | Sus datos, que mostrarían cuevas y ores lejanos, no llegan a los clientes. Los clientes siguen viendo terreno lejano construido con lo que reciben, que ya está protegido. |
| Mods de información (Jade, WTHIT, The One Probe) | El servidor solo contesta sobre bloques y entidades que el jugador ve: no se puede mirar dentro de un cofre a través de una pared. |
| Otros mods del servidor | Todo lo que envíen con paquetes de Minecraft pasa por el mismo filtro, desde cualquier hilo. |

Lo audible y lo visible se mantienen como en vanilla: sonidos, nombres, cuevas por las que pasas,
la boca de una cueva grande vista desde lejos, ores en acantilados, minar sin parpadeos…

## Instalación

1. En *Releases*, descarga el jar de tu versión de Minecraft: `Antixray-rose-<versión>.jar` (por ejemplo `Antixray-rose-1.21.1.jar`).
2. Cópialo a la carpeta `mods/` de tu **servidor** NeoForge. Los clientes no necesitan nada.
3. Arranca el servidor. Se crea `config/antixray_rose-common.toml` con una clave privada nueva (`oreSeedSalt`): no la compartas.

| Minecraft | NeoForge mínimo | Java |
|---|---|---|
| 1.20.4 | 20.4.253 | 17 |
| 1.21 · 1.21.1 · 1.21.2 · 1.21.3 · 1.21.4 · 1.21.5 | 21.0.167 · 21.1.268 · 21.2.1-beta · 21.3.100 · 21.4.161 · 21.5.101 | 21 |
| 1.21.6 · 1.21.7 · 1.21.8 · 1.21.9 · 1.21.10 · 1.21.11 | 21.6.20-beta · 21.7.25-beta · 21.8.57 · 21.9.16-beta · 21.10.64 · 21.11.48 | 21 |
| 26.1 · 26.1.1 · 26.1.2 · 26.2 · 26.3 | 26.1.0.19-beta · 26.1.1.15-beta · 26.1.2.130 · 26.2.0.95 · 26.3.0.119 | 25 |

Todas las versiones hacen exactamente lo mismo.

Para un mundo **nuevo**, puedes activar `saltStructures = true` antes de generarlo.

## Configuración

Archivo `config/antixray_rose-common.toml`. Cada opción está explicada dentro del archivo y se recarga
sola al guardarlo. Las más importantes:

| Opción | Por defecto | Qué hace |
|---|---|---|
| `engineMode` | `3` | 1 = ocultar ores · 2 = ores falsos por bloque · 3 = ores falsos por capa (menos datos). |
| `dimensions` | overworld, nether, end | Dimensiones protegidas y altura máxima. |
| `hideAllBlockEntities` | `true` | Oculta cofres y demás bloques con datos hasta que se ven. |
| `hideExposedOres` | `true` | Oculta ores en paredes de cuevas hasta que el jugador los ve. |
| `hideCaves` | `true` | Oculta las cuevas que el jugador no ve. |
| `hideEntities` | `true` | Anti-ESP: no envía entidades sin línea de visión. |
| `farCaveRevealDistance` | `256` | Hasta dónde se ve la boca de una cueva lejana, como en vanilla. |
| `asyncChunkPreparation` | `true` | Prepara los chunks en segundo plano para no cargar el hilo principal. |
| `blockedModChannels` | Distant Horizons, LOD Server Support, Voxy | Mods de terreno lejano cuyos datos se bloquean. Vacía la lista para permitirlos. |
| `spectatorsSeeEverything` | `true` | Los espectadores (moderadores) ven todo. |
| `saltOreGeneration` | `true` | Los ores de chunks nuevos no se pueden predecir con la semilla. |
| `saltStructures` | `false` | Lo mismo con las estructuras. **Solo para mundos nuevos.** |

## Rendimiento

Pensado para no notarse:

- **Chunks preparados en segundo plano:** el hilo principal solo copia datos ya listos y comparte cada chunk entre todos los jugadores.
- **Comprobaciones solo cuando algo cambia:** un jugador quieto, construyendo o en un menú casi no cuesta nada.
- **Presupuesto fijo de CPU por tick.**

En el modo 3 se envían incluso menos datos que en vanilla.

Prueba de carga con 40 jugadores moviéndose sin parar por un mundo lleno de cuevas: el mod añade
unos 4,5 ms por tick, de los 50 ms que dura un tick. Cuando todos llegan a la vez a una zona nueva,
los chunks cuestan unos 9 ms en el hilo principal en vez de 240 ms.

## Preguntas frecuentes

**¿Los jugadores necesitan el mod?** No. Es solo de servidor.

**¿Se nota que está puesto?** No para un jugador normal. Solo quien usa x-ray o ESP nota que no le sirve.

**¿Funciona en un mundo ya existente?** Sí. La sal de ores solo afecta a los chunks que se generen a partir de ahora.

**¿Puedo ver todo como administrador?** Sí, en modo espectador.

**Veo ores falsos con x-ray en mi propio servidor.** Es lo esperado: es lo que ve cualquiera que use x-ray.

**¿Funciona con Distant Horizons?** Sí. Los jugadores con Distant Horizons ven terreno lejano construido con lo que reciben, que ya está protegido. Si instalas Distant Horizons también en el servidor, sus datos de terreno lejano se bloquean, porque enseñarían cuevas y ores. Puedes permitirlos vaciando `blockedModChannels`.

**¿Funciona con Jade o The One Probe?** Sí. Solo muestran información de lo que el jugador ve de verdad.

**¿Funciona en Paper, Spigot o Fabric?** No. Es un mod para NeoForge.

**Problemas o sugerencias:** abre un *issue* en este repositorio.

## Derechos de autor y licencia

© 2026 el autor de este repositorio. **Todos los derechos reservados.**

Puedes descargar el mod desde aquí y usarlo, sin modificar, en tus servidores. **No** está
permitido volver a subirlo ni redistribuirlo, venderlo, modificarlo, descompilarlo, presentarlo
como propio ni usarlo para entrenar inteligencia artificial. Condiciones completas en
[`LICENSE`](LICENSE).

*Antixray-rose no es un producto oficial de Minecraft. No está aprobado por Mojang ni por Microsoft ni asociado con ellos.*

---

## English

**Server-side anti-xray and anti-wallhack for NeoForge** (Minecraft 1.20.4, 1.21–1.21.11 and 26.1–26.3). Players need nothing installed.

- **What it stops:** x-ray mods and resource packs, cave finders, chest/base ESP, entity ESP, block probing and seed-based ore finders.
- **What legit players notice:** nothing. Everything looks and sounds like vanilla.
- **Also covers other mods:** far-terrain streaming (Distant Horizons servers, LOD Server Support, Voxy) is blocked, and info mods (Jade, WTHIT, The One Probe) only answer about what the player can see.
- **Performance:** chunks are prepared on background threads; checks only run when something changes.
- **Install:** download `Antixray-rose-<Minecraft version>.jar` from *Releases* and drop it into your server's `mods/` folder. Settings are in `config/antixray_rose-common.toml`.
- **License:** © 2026 the author of this repository, all rights reserved. You may run the official jar, unmodified, on your servers. Re-uploading, redistributing, selling, modifying, decompiling, claiming it as your own and AI training are not allowed. See [`LICENSE`](LICENSE).
