# Image editor and effects

[English](Image-Effects) | [简体中文](Image-Effects.zh.CN)

## Projects and export

Create or open an image project in the creation workspace. The editor supports layers, brushes, selections, cropping and image effects, with undo/redo.

Save as **`.vpd`** to keep the editable project and layers. Export a finished image as PNG, BMP, JPEG or JPEG XR for use outside the editor. Exporting an image is separate from saving the editable project. Unsaved changes prompt when closing; save important work before leaving.

## Canvas effects

Select a layer and open the effects controls. Preview the result, then complete the operation to apply it or cancel to restore the prior state. Available effects include:

| Group | Examples |
| --- | --- |
| Color and tone | Grayscale, invert, exposure, brightness, saturation, hue, contrast, temperature/tint, highlights/shadows |
| Artistic | Sepia, emboss, posterization |
| Spatial and light | Blur, sharpen, vignette, glow, bloom, ripple, straighten, edge detection, morphology, noise |
| Advanced | Gamma, HSB, luminance to alpha, chroma key, fog, glass, coloring |
| Blending | Multiply, screen, overlay, soft light |

Use the selected effect's controls for its actual parameter range; not every effect uses the same sliders. Most rendering uses Win2D, with custom shaders for selected effects. [Current effect mapping](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/src/StaticImg/Utils/EffectMap.cs).

## Drawing and hardware acceleration

The main-interface hardware-acceleration setting determines supported drawing-device creation on the next interface start. If a graphics-device error stops editing and saving, follow the message and reopen the last saved project. Do not assume unsaved GPU-backed content can be recovered; save regularly.

These canvas edits differ from [wallpaper playback effects and presets](Effect-Presets), which customize presentation without exporting a new edited image.
