# VR Physics Interaction

A Unity VR demo of physics-based hand interaction built with the **Auto Hand** package, set in a garage with tools and props.

## What it shows

- **Gas torch valve:** `GasTorchController` reads the hinge angle of a physical valve (`PhysicsGadgetHingeAngleReader`) and scales the flame between a minimum and maximum size, showing the value as text.
- **Reposition player:** `CustomScript` toggles the player and tracked rig between a "sit" and a "drop" position.
- Grabbable props: sledge hammer, propane torch, crates, tool trolleys and a fruit pack, plus fire and explosion particle effects.

## Layout

| Path | Contents |
|---|---|
| `Scripts/` | The two project scripts above |
| `Garage/` | Garage environment, materials and textures |
| `Models3D/` | Props (hammer, torch, crate, trolleys, fruit pack) |
| `ParticlePack/` | Third-party particle effects |

## Requirements

Unity with an XR setup and the Auto Hand package (a third-party asset, not included here). The repository is large (about 600 MB) because it contains the 3D assets. Third-party assets keep their own licences.
