# Ear & Tail Physics (R&C1)

A native mod for [OpenRAC](https://openrac.dev)'s port of **Ratchet & Clank (PAL and NTSC-U)**, the
first game. Ratchet's ears and tail get physics of their own, in the style of KawaiPhysics: they
bend from the base, trail behind when he runs, flop when he lands and shake in the wind. Everything
is added on top of the game's own animation. It is purely visual: the game doesn't notice.

It is the Ratchet & Clank 1 sibling of
[Ear & Tail Physics](https://github.com/chistianh/rac2-ear-tail-physics) for Going Commando:
same physics, same feel, its own mod so each player picks the games they want it in.

*(Español más abajo.)*

## Install

In the OpenRAC launcher, **Mods → Add from a link**, and paste this repository's address. The
launcher downloads the right build for your computer and offers updates.

## What you'll see

- **Inertia:** start, stop, turn or jump and the ears and tail lag behind, then swing back and
  settle.
- **Running wind:** the faster he goes, the further back the ears and tail are swept, with a light
  flutter at the tips. With Clank on his back, the ears pass over him.
- **Wind in the levels:** each level is split into zones. Some are calm, others have a breeze that
  changes direction slowly and comes in gusts. Standing still in a windy spot, his ears move with
  it.
- **Cutscenes:** the game's in-engine cutscenes (Veldin's intro, the arrival on Novalis...) get the
  same physics, with half the wind. The pre-rendered movies are video, so there is nothing to move
  there.

## What it needs

- OpenRAC with the mod interface 1.35 or later, Ratchet & Clank **PAL** (SCES-50916) or **NTSC-U**
  (SCUS-97199). The Japanese disc is not supported yet.
- The mod ships no game data. It reads Ratchet's skeleton from the model that the OpenRAC extractor
  took from your own disc (`moby_0.glb`). Without it, the mod does nothing.
- Works together with other mods that pose Ratchet, such as Lock Strafe: their joint changes add
  up.

## Known limits

- The wind also blows indoors and in caves for now.
- After a hard landing an ear can fold far enough to touch his head: there are no collisions
  between the ears and the body yet.

## Build

```sh
python3 tools/fetch_sdk.py
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Pushing a tag `v<version>` builds it on every platform and publishes the release
(`.github/workflows/build.yml`).

Made with the help of Claude (an AI assistant). Licence: GPL-3.0-or-later.

---

# Físicas de orejas y cola (R&C1)

Mod nativo para el port de **Ratchet & Clank (PAL y NTSC-U)**, el primero, de OpenRAC. Las orejas y
la cola de Ratchet tienen físicas propias, al estilo de KawaiPhysics: se doblan desde la base, se
quedan atrás al correr, rebotan al caer y se mueven con el viento. Todo va encima de la animación
del juego. Solo se ve: el juego no se entera. Es el hermano para R&C1 de [Ear & Tail
Physics](https://github.com/chistianh/rac2-ear-tail-physics) de Going Commando: un mod aparte para
que cada jugador elija en qué juegos lo quiere.

- **Inercia:** al arrancar, frenar, girar o saltar, orejas y cola se quedan atrás y vuelven.
- **Viento al correr:** cuanto más rápido va, más hacia atrás se van, con un ligero temblor en las
  puntas. Con Clank a la espalda, las orejas pasan por encima de él.
- **Viento en los mapas:** cada mapa tiene zonas tranquilas y zonas con brisa y ráfagas que cambian
  despacio de dirección.
- **Cinemáticas:** las del motor del juego (la intro de Veldin, la llegada a Novalis...) también
  tienen físicas, con la mitad de viento. Las de vídeo no tienen nada que mover.
- El mod no trae datos del juego: lee el esqueleto de Ratchet del modelo que el extractor de OpenRAC
  sacó de tu disco. Funciona junto a otros mods que mueven a Ratchet, como Lock Strafe.
- De momento también sopla bajo techo, y una oreja puede tocar la cabeza al caer de golpe.
- Discos PAL y NTSC-U (el japonés aún no). Hecho con ayuda de Claude (una IA). Licencia
  GPL-3.0-or-later.
