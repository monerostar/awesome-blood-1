# Badge renderer

Renders the plastic drop badges (`assets/drops/`) and the bar chart sprite sheet (`assets/bars/`)
with Blood's own [`ui`](https://github.com/anomalyco/blood/tree/HEAD/pkg/ui) package, offscreen. Run
it only when the look changes; the README workflow assembles each project's chart from the committed
sprites on a plain CPU.

```sh
cd tools/badges
blood pkg fetch
blood run badges.main
```

Needs Blood and what `ui` needs to draw: the Xcode Command Line Tools on macOS, or a Vulkan driver
and `wgpu-native` on Linux.

- `light.blood` works out the light at a point: the shapes' signed distances, plastic and glow.
- `canvas.blood` turns that into a `ui` triangle mesh with a vertex on every pixel's centre, draws it
  on a clear headless surface and reads the pixels back.
- `main.blood` holds the badges themselves: colours, sizes and the sprite sheet.
- `prototypes/` draws the sheets the look was chosen from, into `build/prototypes`:
  `blood run badges.prototypes.main`.

The shapes and lighting are ported from Rune's rune-fx shaders and are MIT-licensed by Anomaly; see
[`LICENSE`](LICENSE).
