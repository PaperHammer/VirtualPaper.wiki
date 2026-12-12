# Local AI image and video tools

[English](AI-Features) | [简体中文](AI-Features.zh.CN)

VirtualPaper processes media locally with ONNX Runtime. Inputs are not uploaded for inference. Web wallpapers, updates and dependency installation may still use the network. Read the first-use AI notice and use material you have permission to process; AI does not grant additional rights.

## Style transfer

1. Create a task and choose the content image.
2. Select a built-in style or a custom reference. Double-clicking a style confirms it and closes the style library.
3. Adjust **Style strength** and optionally **Keep original colors**. Start the task when ready.
4. Preview, save or import the completed result.

The AdaIN stage processes at a bounded working size, followed by automatic resolution restoration to the original dimensions. Transparency is preserved. Some reconstructed detail can differ from the original. Style transfer itself uses the CPU; **Use GPU** controls the following resolution-restoration stage. Zero strength copies the original without model inference.

## Image enhancement

Choose **Quality Restore** to enhance detail at the original size, or **Super Resolution** for a target size. Images and videos share **1×, 2×, 4×, 8×** and **2K, 4K, 6K, 8K** presets; resolution presets retain aspect ratio. 8× requires the GPU option. The interface checks unavailable output sizes before starting.

1× skips super resolution; it is distinct from Quality Restore, which still performs enhancement. Models reconstruct plausible detail rather than recover information with certainty.

## Video enhancement — experimental

Video processing is currently experimental.

- Input: MP4, M4V, MOV, MKV, AVI, WMV, ASF, 3GP and 3G2. The output keeps the source container and copies original non-primary-video tracks, chapters and supported metadata. WebM is not an enhancement input.
- Choose **Quality** or **Fast** for video restoration/upscaling. Fast uses a lighter model; processing time and appearance depend on the material and hardware.
- Keep source FPS or select **24, 30 or 60 FPS**. When raising FPS, enable **AI frame interpolation** for locally generated intermediate frames. **1×** permits interpolation without super resolution.
- Output size/FPS/container capability is checked before processing. Some source containers cannot hold the larger HEVC outputs; MP4, MOV and MKV support those outputs within the checked limits.
- Video input is limited to supported 8-bit SDR sources. HDR/high-bit-depth files are rejected to avoid silent precision or color loss.

Each enhancement task owns its model session and releases it afterward. Concurrent high-resolution tasks can still compete for GPU memory and compute. Short, low-resolution or low-FPS material is the intended starting point; long videos and 4K/8K output can take substantial time even with GPU processing.

## Preview, compare and retain results

**Preview** opens only the result in the normal wallpaper preview, or the associated player for unsupported library containers. **Compare** shows source and result with a draggable divider. Video comparison uses synchronized playback and enables result audio by default; source audio stays muted.

Tasks show remaining-time estimates while processing and elapsed time on completion. Estimates can change as progress accumulates. The thumbnail is independent of the finished result.

Save to a file or **Import** before closing if you want to retain a result. Import is available only for library-supported formats. Closing with running tasks or unretained results prompts for confirmation; disabling a completed-result reminder does not save files.

## GPU, fit to screen and depth

Enable hardware acceleration in General settings and restart the main interface to expose supported task-level GPU choices. Supported GPU failures can fall back to CPU. The switch does not guarantee faster execution on every device.

**Fit to screen** can enhance a selected library/local image before applying it. **Depth Anything V2** estimates depth locally for 3D parallax and depth of field, reusing valid depth maps. This depth flow has no separate task-level GPU selector. Model files are bundled with the installation; current tools use AdaIN, Real-ESRGAN, Depth Anything V2 and RIFE.
