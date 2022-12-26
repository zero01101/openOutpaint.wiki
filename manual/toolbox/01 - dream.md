### Dream

![](../../images/manual/dreamtool.png)

The bread-and-butter tool of openOutpaint, used for txt2img on blank space, outpainting, and masked inpainting.

- Click on an empty area of the canvas to request a new dream (equivalent to txt2img)
- Including a section of the previously generated image will begin the outpainting process, dreaming new details against the context of the existing image

This tool will generate white marching ants while an active dream processing operation is in progress.

You can queue as many dreams to be processed as you'd like. Queued dreams can be canceled before processing, and their unprocessed regions are displayed in blue marching ants.

![](../../images/manual/dreamqueueing.png)

You can also drag an arbitrary reticle to create a custom region dream. You may need to enable the HRfix option depending on the size of your region. Once the rectangle is drawn, left-click while the cursor is inside the region (the border will turn red) to confirm the region, or right-click anywhere to cancel the custom reticle.

![](../../images/manual/arbitraryreticle.gif)

**Dream Context Menu**

![](../../images/manual/dreamcontext.png)

- _Cursor Size_: adjusts the openOutpaint reticle size (and Stable Diffusion resolution _if Sync cursor size_ is enabled).
- _Snap to Grid_: enables or disables grid snapping for reticle placement
- _Invert Mask_: enables or disables A1111 mask inversion - _red_ masks have their contents mutated, while _blue_ masks have their contents preserved. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#masking-mode) for further details.
- _Keep Unmasked_: mainly useful for unsynced resolution/cursor size scenarios with cursor sizes much larger than the render resolution, to increase inference knowledge of surrounding area - however, this brought the side effect of lowering the resolution of the entire targeted region, as Stable Diffusion was, in essence, working with an image downscaled to the resolution slider value, regardless of the cursor size. This option employs replacement of unmasked pixels with the original resolution content after dream completion. See [here](https://github.com/zero01101/openOutpaint/issues/99) for more context and information.
- _Keep Unmasked Blur_: sets the pixel width of a Gaussian blur over the border of mask brushed inpaint regions and surrounding unmasked dream. Only available if "Keep Unmasked" is enabled.
- _Preserve Brushed Masks_: if enabled, prevents masks drawn on the image from being automatically removed after the dream is generated.
- _Overmask Px_: Possibly better described as "edge feathering", programmatically adds x pixels of semi-random mask blotching over image boundary edges to attempt to increase coherence and camouflage seams - please see [this discussion](https://github.com/zero01101/openOutpaint/discussions/27) for further information.
