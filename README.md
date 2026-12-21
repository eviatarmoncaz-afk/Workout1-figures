# Workout 1 figures

Twelve transparent 768 × 768 PNG stills with a matching start pose for each
of the eleven strength exercises. The MakeHuman/MPFB figure uses gold for primary
muscle regions and cyan for assisting regions. The colors are schematic.
Both poses use the same camera and framing within an exercise.

## CDN

Replace `<commit>` with the full SHA of the render commit and `<exercise-id>`
with an ID from the list below. The root file is the active pose. The optional
second path is for rest before the next set.

```
https://cdn.jsdelivr.net/gh/eviatarmoncaz-afk/workout1-figures@<commit>/<exercise-id>.png
https://cdn.jsdelivr.net/gh/eviatarmoncaz-afk/workout1-figures@<commit>/start/<exercise-id>.png
```

Running uses only `run.png`. These are static images for state updates.
Keep the aspect ratio and transparency, and pin both paths to the same commit.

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
