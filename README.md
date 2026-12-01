# Tank Battle

A single-player tank combat game made in Unity. Everything in it is generated in code: the
maps, the tank models, the textures, the effects, the interface and the sound. The only
outside asset is one engine recording.

https://github.com/user-attachments/assets/69ad8d54-38fd-4531-acd9-dc8d6dcc2a47

![Battle](media/battle.png)

## What it is about

- **Armour that behaves like armour.** Sloped plates, ricochets, overmatch, spaced armour,
  AP and HE shells, damaged parts and ammo-rack explosions. Where you hit matters more than
  what you drive.
- **35 real tanks** from the Second World War to about 1970, from the USSR, Germany, the US,
  Britain, France and Austria, with their real armour, guns, size, weight and speed. Every
  model is built from code.
- **Tank designer.** Hull, turret, gun, engine and armour; weight comes from the steel, so
  armour costs speed. Prices come from what a tank can do in a fight.
- **AI team-mates and enemies** that find cover, fight hull-down, flank, focus fire and
  retreat to reload.
- **Four procedural maps** (countryside, city, canyon, forest) on hilly 600 m terrain, with
  summer and winter versions, times of day, rain and snow.
- **Modes:** Battle (you and AI team-mates, up to 15 against 15), Simulation (AI against AI)
  and Challenge (30 levels: build a team on a budget, or play a scenario).

![The 35 tanks, as the game renders them](media/tanks.png)

![The four maps](media/maps.png)

## Technical notes

- [Armour and ballistics](docs/armour-and-ballistics.md): from the gun to a damage number
- [The AI](docs/ai.md): where the computer players stand, what they shoot and when
- [Simulation](docs/simulation.md): designs, driving, hills and collisions

## Built with

Unity 6 and C#: about 22,000 lines in 99 scripts, no Asset Store packages.
Studio: AOA. Current version: 0.6.1 (Windows and macOS).

The source code is private. If you would like to see it, get in touch.

## Credits

Engine sound: "Engine-loop heavy vehicle/tank" by Nayckron, based on work by qubodup
([OpenGameArt](https://opengameart.org/content/engine-loop-heavy-vehicletank)), CC-BY 3.0.
