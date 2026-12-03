# Archeo

A cooperative excavation game in development. Dig into cave walls, uncover fragile artifacts, and haul your finds back to the surface to meet the expedition quota.

## Gameplay

| Dig through the cave | Cave creatures |
| :---: | :---: |
| ![A player digs into the cave wall with a shovel](docs/media/archeo-dig.gif) | ![A spider approaches and a worm emerges from a nearby tunnel](docs/media/archeo-spider-and-worm.gif) |

### Hand winch and artifact delivery

![A player operates a winch, lifts an artifact, and delivers it to the quota zone](docs/media/archeo-winch-quota.gif)

A player brings an artifact up with the winch, carries it across the delivery line, and sees it count toward the quota.

## Technical highlights

- **Procedural caves:** Players generate the same starting cave layout from a shared seed.
- **Deformable terrain:** Marching Cubes turns a density field into a diggable cave mesh. Unity Jobs and Burst handle terrain density work.
- **Networked loot:** One authority selects and spawns the artifacts as network objects. Other clients receive those same objects rather than generating their own loot.

**Stack:** Unity, C#, Photon Fusion 2, Unity Jobs and Burst.

This repository contains gameplay footage and project notes only. Source code and playable builds are not included.
