### Img2Img

![](../../images/manual/img2imgtool.png)

This tool allows for img2img functionality against existing dreams.

Note that including "empty" (transparent) space within an img2img reticle target will result in flat black. Generally, the Img2Img tool is **not** recommended for outpainting use.

This tool will generate white marching ants while an operation is in progress.

Just like the Dream tool, you can queue as many instances as you'd like, and draw arbitrary reticle rectangle regions.

_[PROTIP](https://doomwiki.org/wiki/Protip_meme): try leaving your prompt completely empty, enable "Invert Mask", and use img2img over an existing dream section to get "variations" of the existing content_

**Img2Img Context Menu**

![](../../images/manual/img2imgcontext.png)

- _Cursor Size_: adjusts the openOutpaint reticle size
- _Snap to Grid_: enables or disables grid snapping for reticle placement
- _Invert Mask_: enables or disables A1111 mask inversion - _red_ masks have their contents mutated, while _blue_ masks have their contents preserved. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#masking-mode) for further details. **_If you are using img2img over a color brush sketch with "affect mask" enabled, disable this option._**
- _Keep Unmasked_: mainly useful for unsynced resolution/cursor size scenarios with cursor sizes much larger than the render resolution, to increase inference knowledge of surrounding area - however, this brought the side effect of lowering the resolution of the entire targeted region, as Stable Diffusion was, in essence, working with an image downscaled to the resolution slider value, regardless of the cursor size. This option employs replacement of unmasked pixels with the original resolution content after dream completion. See [here](https://github.com/zero01101/openOutpaint/issues/99) for more context and information.
- _Keep Unmasked Blur_: sets the pixel width of a Gaussian blur over the border of mask brushed inpaint regions and surrounding unmasked dream. Only available if "Keep Unmasked" is enabled.
- _Preserve Brushed Masks_: if enabled, prevents masks drawn on the image from being automatically removed after the dream is generated.
- _Inpaint Full Resolution_: enables or disables A1111 full resolution inpainting - see [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#inpaint-at-full-resolution) for further details.
- _Denoising Strength_: sets the A1111 img2img denoising strength value
- _Border Mask Gradient_: applies a soft gradient to the border mask if applied
- _Keep Border Size_: if set greater than 0, this prevents the content of the image _X_ pixels away from the image edge from being modified.
