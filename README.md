# Workout 1 figures

Twelve transparent 768 × 768 PNG stills for the Workout 1 widget. The existing
male MakeHuman/MPFB figure uses gold for primary muscle regions and cyan for
assisting regions. These regions are schematic teaching annotations, not measured
muscle activity. The images are static, not animated exercise clips.

## CDN

The widget expects the images at the repository root, pinned to the commit that holds
the current render (the `v1` tag holds the first render):

```
https://cdn.jsdelivr.net/gh/eviatarmoncaz-afk/workout1-figures@5153fd7778f5b44c91d72a0e67495bdaca0afd15/<exercise-id>.png
```

Exercise IDs: `run`, `leg-press`, `leg-curl`, `hip-abduction`, `incline-press`,
`pulldown`, `chest-fly`, `low-row`, `shoulder-press`, `triceps`, `biceps`, `crunch`.

Preserve transparency and aspect ratio when fitting an image to a widget. The
host must support remote images; a successful CDN request does not prove native
WidgetKit caching or rendering. For future image changes, push a new commit (or tag)
and move the widget to it, instead of replacing files under an existing pin.

## Attribution

The anatomical base mesh and graphical output are from MakeHuman/MPFB, CC0:
https://github.com/makehumancommunity/mpfb2
Pinned source: `30c159e4632ce72a6c0c6ec9650987cf432608cc`.
The full CC0 asset license is included in `LICENSE`.

The motion-builder provenance is Desk Break by Shlomy Reshef:
https://github.com/shlomorsh/desk-break
Pinned source: `8d475aa476b2c0e9ec6d09d8558faf17161e19ef`.
Its MIT notice is included in `LICENSE-desk-break.txt`.

The manifest records per-image hashes, dimensions and the sampled pose/view.
