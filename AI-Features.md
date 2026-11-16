# Local AI image tools

[English](AI-Features) | [简体中文](AI-Features.zh.CN)

VirtualPaper processes images locally with ONNX Runtime. The image and style reference are not uploaded for inference. This does not prevent Web wallpapers, updates or dependency installation from using the network.

Read and acknowledge the first-use AI notice before processing. Use source images and style references you have permission to use; AI processing does not grant additional rights. See [AI processing and rights](https://github.com/PaperHammer/VirtualPaper/blob/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/doc/legal/en-US/README.md#ai-processing-and-rights).

## Style transfer

1. Create a style-transfer task in the AI tools page.
2. Choose the content image and a preset or custom style reference.
3. Configure the offered options and start processing.
4. Preview the result, save it to a file, or add it to the wallpaper library.

The AdaIN model transfers visual style and color statistics. It reduces images for processing and restores the output to the content image's size; some detail can be lost. Style transfer itself uses the CPU. If optional enhancement is enabled, that enhancement stage can use the GPU when requested and available.

## Image enhancement

The Real-ESRGAN model offers detail restoration and 2×/4× enlargement. Restoration returns to the source dimensions; enlargement increases the output dimensions. These are reconstructed results, not a promise to recover the exact original detail.

When main-interface hardware acceleration is enabled, choose whether to use the GPU for enhancement. If unavailable, supported failures fall back to CPU processing. With acceleration disabled, the GPU task option is hidden and processing uses the existing CPU path.

## Fit to screen

The fit-to-screen dialog accepts a library image or a file from your computer. Choose how it fits the display and, when needed, use optional enhancement before applying it. Loading feedback does not require a separate task page.

## Depth-based 3D parallax

Choosing depth parallax for a supported image invokes **Depth Anything V2** locally. Its depth map makes foreground and background move differently. Existing depth maps are reused when valid. Depth estimation has no separate task-level GPU selector in this flow.

## Save results and manage resource use

AI results in the task page are temporary until saved to a file or added to the library. The application warns before closing with running tasks or completed results that have not been retained. You can disable the repeated reminder for completed results; this does not save their files. Temporary results can be cleaned on the next launch.

Processing time and memory depend on image dimensions, model, hardware and running tasks. Enhancement uses overlapping tiles to bound working memory. Cancellation is cooperative and can wait for the current processing stage; it is not guaranteed to be instantaneous.

Models are loaded from the installed `Plugins/ML/` directories and reused or pooled where appropriate. The current models are AdaIN, Real-ESRGAN and Depth Anything V2. See [model implementation](https://github.com/PaperHammer/VirtualPaper/tree/1ef3be86cdfa78cf319bfa5795b60303e7ebe367/src/VirtualPaper.ML) for developer details.
