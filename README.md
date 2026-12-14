# Advanced Groom Solver

An Unreal Engine plugin that simulates long groom hair in real time, made against flicker and shimmer. The hair lies calmly on the clothes
and the skin you see, and it goes back to its style after a fast motion instead of ending up in the face.

Works with grooms (strands), for example on MetaHumans: hair, ponytails, long beards. One right click sets a character up.

![The simulated guide hairs in the wind: the engine's two solvers and Advanced Groom Solver](media/AdvancedGroomSolver_Guides.jpg)

**Coming to Fab.** Videos: [third person](media/AdvancedGroomSolver_ThirdPerson.mp4), [wind](media/AdvancedGroomSolver_Wind.mp4)

## Made against flicker and shimmer

Long simulated hair that lies on shoulders and clothes tends to flicker and shimmer, most visibly in calm shots: a dialogue, a close-up, slow
breathing. This solver is built to prevent that at its source, instead of smoothing it afterwards:

- The hair is drawn in the same frame it was solved in, not one frame behind the head
- Contact with clothes fades in and out and is averaged over the cloth around the hair. A strand does not jump from one triangle to the next
- The result does not depend on the order in which the graphics card works: the same input gives the same hair
- The number of simulated guides does not change when the camera moves
- The time steps always cover the frame exactly, so an uneven frame rate does not make the hair tremble

## Features

- Collides with the visible skeletal meshes, triangle by triangle: body, clothes, a hat. No capsules to place
- Keeps the hairstyle while running, jumping and turning
- Set Up by right click: makes the guide hairs, the binding and the component. Your original groom is not changed
- Check says in plain words what is missing, Remove takes everything off again
- Five presets from firm to flying and sliders for style, stiffness, swing, cohesion, air drag and grip
- Wind as one value, from a Blueprint or keyed in Sequencer
- Clothes that are hidden while the game runs are left out until they are back
- Characters far from the camera are solved less often

![The same jump with the engine's solvers and with Advanced Groom Solver](media/AdvancedGroomSolver_Jump.jpg)

## Requirements

- Unreal Engine 5.9, Windows
- DirectX 12, Shader Model 6 and the Compute Skin Cache. If they are off, Set Up offers to turn them on and restarts the editor
- A character Blueprint with a groom that is bound to its head mesh, as every MetaHuman has it

## Getting started

1. Enable **Advanced Groom Solver** under Edit > Plugins and restart the editor.
2. Right-click the character Blueprint in the Content Browser, or the character in the level, and choose **Advanced Groom Solver > Set Up**.
3. Press **Play**. Then save all.

## Settings

Select the component **GroomSolver** in the character Blueprint.

### What is simulated

| Setting | Set Up fills in |
| --- | --- |
| Hair Names | Every groom with strands of 5 cm or more, whatever it is called |
| Collider Names | Every visible skeletal mesh that reaches into the space around the hair |
| Head Bone | `head`. **If the bone of the head has another name in your skeleton, choose it here.** Check tells you |
| Collide With Hidden Meshes | Off. Turn it on to use a simple invisible stand-in for the body |
| Full Rate Distance | 5 m. Characters further away are solved in every 2nd to 4th frame. 0 = always every frame |

The lists are yours: add or remove names and run Set Up again, it keeps them. All simulated grooms have to be bound to the same head mesh.

### How it looks

1. Open the character Blueprint and select the component **GroomSolver**.
2. In the Details panel, under **Advanced Groom Solver > Look**, choose a **Preset**. It fills in the sliders below it.
3. Change single sliders if you like.

To change it while the game runs, for example when a storm comes up, call **Apply Preset** on the component.

| Preset | For |
| --- | --- |
| Firm | Stiff, short or sprayed hair: barely leaves the style |
| Natural | Dialogue, cutscenes, close-ups: calm, close to the groomed style |
| Soft | Walking and talking: a little looser than Natural |
| Loose | Wind and fast motion: flies and comes apart into strands |
| Flying | Storm, falling, dramatic shots: flies furthest and settles slowest |

| Slider | More of it means |
| --- | --- |
| Style Strength | Returns faster to the groomed style |
| Bend Strength | Stiffer strands |
| Swing Distance | The tips may fly further from the style |
| Cohesion | Strands move together. Less = they come apart |
| Air Drag | The air slows the hair down more |
| Calm | Slow swinging stops earlier |
| Clothing Distance | More room between hair and clothes |
| Grip | Clothes hold the hair that lies on them |

**Wind** is a push in cm/s² in world space (gravity is 980).

![Wind](media/AdvancedGroomSolver_Wind.jpg)

## Python

```python
import unreal

character = unreal.load_asset("/Game/Characters/BP_Hero")
unreal.AdvancedGroomSetup.set_up_character(character, [])          # or ["Hair", "Beard"]
problems = unreal.AdvancedGroomSetup.check_character(character)    # 0 = ready
unreal.AdvancedGroomSetup.remove_from_character(character)
```

## Troubleshooting

Choose **Check** first. The result is in the message log *Advanced Groom Solver*.

| You see | Do |
| --- | --- |
| The hair stands still | Check names the reason. Directly after the first start Unreal still compiles shaders, wait a moment |
| Strands show through a jacket | Raise Clothing Distance. Is the jacket's mesh in Collider Names? |
| The hair hardly moves in the wind | Preset Loose |
| A long beard does not move | Add its component to Hair Names and run Set Up again |

## Performance

![What one character costs](media/AdvancedGroomSolver_Performance.jpg)

The simulation runs on the graphics card and costs time for every character. The engine's default groom physics is much cheaper, so use
this plugin where the hair is seen: the player, main characters, cutscenes.

## Good to know

- Grooms only. Hair made of polygon cards is not simulated.
- Hair collides with clothes and skin, not with other hair.
- Up to 32 points per guide hair, and 524,288 triangles in all the meshes the hair lies on together.
- After a hard camera cut the hair settles within a few pictures.

## Support

Bugs and feature requests: [GitHub issues](https://github.com/ITemre/AdvancedGroomSolver/issues)

## License

Advanced Groom Solver will be sold on Fab under the [Fab Standard License](https://www.fab.com/eula). This repository contains its
documentation only.
