# Modifications to gpui

This directory is a modified copy of [`gpui`](https://crates.io/crates/gpui)
**0.2.2**, published by the Zed Industries team under the Apache License 2.0.
A copy of that licence is in [`LICENSE-APACHE`](LICENSE-APACHE).

As required by section 4(b) of the licence, the files changed relative to the
published 0.2.2 crate are listed here, and each one carries a notice at the top
of the file saying that it was changed.

## What the fork adds

A Liquid Glass scene primitive reads the current render target for refraction
and blur. On macOS 26+, `NSGlassEffectView` can provide the window background
around the Metal content view.

## Documentation changes

`README.md` documents setup for this vendored copy. `docs/contexts.md` has
shorter descriptions and corrected API wording. `docs/key_dispatch.md` corrects
action declarations, handler signatures, and JSON examples.

## Changed files

| File | Change |
|------|--------|
| `build.rs` | Registers the `LiquidGlass` and `LiquidGlassInputIndex` Metal shader symbols |
| `src/platform.rs` | `enable_liquid_glass()`, and the `WindowBackgroundAppearance::LiquidGlass` variant |
| `src/scene.rs` | `Primitive::LiquidGlass`, its batch, ordering and deduplication |
| `src/window.rs` | `PaintLiquidGlass` painting entry point |
| `src/platform/mac/metal_renderer.rs` | The glass draw path: input capture, blit, and draw calls |
| `src/platform/mac/shaders.metal` | The Liquid Glass vertex and fragment shaders |
| `src/platform/mac/window.rs` | `NSGlassEffectView` window background on macOS 26+ |
| `src/platform/blade/blade_renderer.rs` | Ignores the glass batch — the effect is macOS-only |
| `src/platform/windows/directx_renderer.rs` | The same, for the DirectX backend |
| `src/platform/windows/window.rs` | Treats the new background appearance as transparent |
| `src/taffy.rs` | Explicit `f32` literals, to build on current Rust |

## Example image cleanup

The image, image-gallery, GIF-viewer, and opacity examples now use Bernard Spragg's CC0 harbour photograph. `examples/image/app-icon.png` is a copy of that photo; `harbour-pan.gif` and its generator replace the uncredited cat GIF. Remote image URLs use the same credited source instead of random photographs.

`examples/svg/dragon.svg` has an attribution comment; its artwork is unchanged. `LICENSE-LUCIDE` preserves the license notices for the Lucide-derived SVG fixture. See the repository's `IMAGE-LICENSES.md` for authors and reuse terms.

To compare this fork with the published crate:

```sh
curl -L -o gpui-0.2.2.crate https://crates.io/api/v1/crates/gpui/0.2.2/download
tar xzf gpui-0.2.2.crate
diff -r gpui-0.2.2 vendor/gpui
```

## Dark / Frost materials and fixes

Changes on top of rev `c002c4d3758f934fdfaf173e8214a24eb65a05cd`. The
existing variants (`Regular`, `Clear`, `RegularTinted`, `ClearTinted`,
`Identity`) render as before, except for the medial-axis fix below.

| File | Change |
|------|--------|
| `src/window.rs` | `LiquidGlassVariant::Dark`, `Frost`, `DarkClear` and `FrostClear` (values 5 to 8) |
| `src/platform/mac/metal_renderer.rs` | The new variants take the blurred-backdrop path |
| `src/platform/mac/shaders.metal` | The Dark / Frost material family; a denser Gaussian for it; per-material blur radius and shadow opacity; a fix for the SDF normal on the medial axis |

### Dark / Frost material family

`liquid_glass_family_fragment` shades variants 5 to 8 from a table of
parameters (`liquid_glass_look`):

- **Body**: the backdrop is blurred (sigma = 8 pt × `blur`), boosted in
  saturation, and pulled toward a body color, keeping the `keep` fraction of
  its deviation. A soft-knee luminance ceiling (`luma_cap`, dark materials)
  or floor (`luma_floor`, light materials) keeps text contrast over bright
  or dark backdrops.
- **Lens**: inside a `bevel`-wide rim the backdrop is displaced inward along
  the edge normal with a circular-arc profile, up to `refraction` points at
  the edge; the clear variants spread red and blue by `dispersion`.
- **Light**: a top-down sheen, an inner glow across the bevel, and a thin
  specular rim lit from the top left (`rim_key`) with a weaker reflection at
  the bottom right (`rim_fill`) and a rim all around (`rim_ambient`). Frost
  darkens its far edges slightly (`shade_rim`) so it stays outlined on white.
- **Shadow**: the existing drop shadow geometry with a per-material opacity.

| Variant | Body (sRGB) | keep | sat | luma cap / floor | blur | bevel / refraction (pt) | dispersion | rim key / fill / ambient | shadow |
|---------|-------------|------|-----|------------------|------|-------------------------|------------|--------------------------|--------|
| `Dark` | 0.125, 0.140, 0.175 | 0.32 | 1.35 | cap 0.24 | 1.6 | 18 / 10 | 0 | 0.75 / 0.32 / 0.12 | 0.45 |
| `Frost` | 0.955, 0.968, 0.988 | 0.26 | 1.15 | floor 0.80 | 1.6 | 18 / 10 | 0 | 0.85 / 0.45 / 0.25 | 0.20 |
| `DarkClear` | 0.090, 0.100, 0.130 | 0.55 | 1.30 | cap 0.22 | 0.6 | 16 / 20 | 0.12 | 0.75 / 0.35 / 0.12 | 0.40 |
| `FrostClear` | 0.970, 0.980, 1.000 | 0.45 | 1.20 | floor 0.80 | 0.6 | 16 / 20 | 0.12 | 0.95 / 0.50 / 0.30 | 0.14 |

The family blurs with `sample_liquid_gaussian_fine`: taps at most 1.5 device
pixels apart (up to 24 per side). The original 17-tap kernel at a 12.8 pt
sigma left visible steps and a tile pattern where a hard backdrop edge (the
seam between two plots) passed under the glass. The original variants keep
their 17-tap kernel.

### Medial-axis normal fix

`liquid_glass_normal` returned NaN where both central differences of the SDF
are zero: the center row of a rectangle wider than it is tall, over a length
of width minus height. The NaN displacement sampled black there and drew a
one-pixel dark dash across the middle of wide panels, in every variant. The
normal now falls back to (0, -1) when the gradient vanishes. The lens weight
is zero at that depth, so the fallback direction does not show.
