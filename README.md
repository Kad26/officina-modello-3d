# Officina Modello 3D

Officina is an open-source desktop modeler for furniture, interiors and architectural details. Draw a profile, pull it into a solid and organize the parts in the model tree. You can also import an existing SketchUp `.skp` file and render a saved view locally.

**[Download the RC4 preview](https://github.com/Kad26/officina-modello-3d/releases/tag/officina-v0.1.0-rc.4)**

| Platform | Download | What to expect |
| --- | --- | --- |
| Windows x64 | [Standalone EXE](https://github.com/Kad26/officina-modello-3d/releases/download/officina-v0.1.0-rc.4/Officina-Modello-3D-officina-v0.1.0-rc.4-x86_64-pc-windows-msvc.exe) | Run the executable on a Windows machine with Microsoft Edge WebView2 Runtime. |
| macOS, Apple Silicon or Intel | [Universal DMG](https://github.com/Kad26/officina-modello-3d/releases/download/officina-v0.1.0-rc.4/Officina-Modello-3D-officina-v0.1.0-rc.4-universal-apple-darwin.dmg) | Open the disk image and drag Officina to Applications. This preview uses an ad hoc signature and lacks Apple notarization. Gatekeeper may restrict opening it. |
| Debian or Ubuntu, x86-64 | [Debian package](https://github.com/Kad26/officina-modello-3d/releases/download/officina-v0.1.0-rc.4/Officina-Modello-3D-officina-v0.1.0-rc.4-x86_64-unknown-linux-gnu.deb) | Install the package on a system with WebKitGTK 4.1. |

You can verify your download against the [SHA-256 checksums](https://github.com/Kad26/officina-modello-3d/releases/download/officina-v0.1.0-rc.4/SHA256SUMS.txt). Updates are distributed through [Officina releases](https://github.com/Kad26/officina-modello-3d/releases).

![Officina modeling workspace with the two-column tool palette on the left, drawing area in the center, and materials and model tree on the right](docs/officina-workspace.png)

## Try RC4

- **Find a tool.** The screenshot shows Officina’s Italian interface. Select, Lasso, Paint Bucket and Eraser occupy the first two rows on the left. The refreshed icons use the same drawings in the top and side toolbars.
- **Space copies evenly.** Make a group, then use Move in copy mode to place a copy 2 m away. Type `3/` in the Measurements field and press Enter. The three copies sit at ⅔ m, 1⅓ m and 2 m from the original. Officina also accepts `/3`.
- **Try a solid cut.** Make two overlapping solid groups and select them. Search for Trim to cut one group with the other and keep the cutter. Undo lets you inspect the original parts again.
- **Bring a project.** Import an `.skp` file and inspect its scene cameras, component placements and materials. Compatibility varies by file. Keep external textures available on the test computer when trying Officina Render.

Found a difference in your model? Include your operating system, the version of Officina, what you expected and the steps to reproduce it. For an SKP import, include the SketchUp version that saved the file. [Report an Officina issue](https://github.com/Kad26/officina-modello-3d/issues/new)

## Documentation and credits

The repository includes the [modeling guide](docs/README.md), [renderer notes](docs/RENDERER.md), [plugin documentation](docs/PLUGINS.md) and [build instructions](docs/dev/building.md). For an Officina desktop build, set the environment variable `VITE_OFFICINA=1` before building the frontend.

Officina is an independent derivative of [SketchCraft](https://github.com/jasonsutter87/sketchcraft), originally developed by Jason Sutter and contributors. The source retains the [MIT license and copyright notice](LICENSE). SketchUp is a trademark of Trimble. Officina imports files created with SketchUp and is developed independently of Trimble and ArtCraft.
