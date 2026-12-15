# VOLTEX — Procedural Energy Toolkit for Foundry Nuke

![VOLTEX before and after showcase](images/VOLTEX_Before_After.webp)

**VOLTEX** is a procedural energy toolkit built as a gizmo for Foundry Nuke. It is designed to create and customize energy beams, laser-like effects, plasma and other stylized energy elements directly inside Nuke.

**Created and developed by Adesh Walke**  
**Version:** 1.0.0  
**Tested with:** Foundry Nuke 17.1v3

## Features

- Procedural energy generation using a shape drawn with the built-in Draw Shape control.
- Controls for overall width, colour, blur, core intensity and glow.
- Core and glow noise controls.
- Distortion controls, including animated translation and UV adjustments.
- Flicker controls for speed, intensity, base value, range and random seed.
- Ambient-light controls for illuminating atmospheric elements.
- Motion-blur controls for shapes created with VOLTEX's Draw Shape button.

## Installation

1. Download `VOLTEX.gizmo` from this repository.
2. Copy it into your Nuke user plugin folder (the `.nuke` directory in your user home folder), or into a custom gizmo folder already included in Nuke's plugin path.
3. Restart Nuke.
4. In the Node Graph, press **Tab**, type **VOLTEX**, and create the gizmo.

If you use a separate gizmo folder, make sure that folder is added to Nuke's plugin path through your `init.py`.

## Basic use

1. Create a VOLTEX node.
2. Use **Draw Shape** to open the internal Roto node and draw the energy path.
3. Adjust the shape width, colour, core intensity and glow to suit the shot.
4. Use the Noise, Distortion and Flicker tabs to add variation and animation.
5. For environmental illumination, connect smoke, mist or other atmospheric elements to the Ambient input. Merge multiple ambient elements before connecting them.
6. Composite the VOLTEX output into the main plate using the merge operation appropriate for your shot.

## Motion blur limitation

Built-in Motion Blur is supported only when the alpha shape is created using VOLTEX's **Draw Shape** button. When using an external alpha input, apply motion blur separately with a dedicated Motion Blur node.

## Compatibility

The current release was tested with **Foundry Nuke 17.1v3**. Compatibility with other Nuke versions and operating systems has not been independently verified.

## Download

[Download VOLTEX.gizmo](VOLTEX.gizmo)

## Feedback

Feedback, bug reports and feature suggestions are welcome. Please use the repository's Issues section.

**Created & developed by Adesh Walke**  
[GitHub profile](https://github.com/adeshwalke-27)

---

**License:** No separate license has been specified for this release. Please contact the author before redistributing or modifying the tool.
