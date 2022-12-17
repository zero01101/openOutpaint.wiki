# openOutpaint Usage Manual

Current against: v0.0.10

## Nearly universal controls

| Shortcut Key        | Description                                              | Tool Image                                |
| ------------------- | -------------------------------------------------------- | ----------------------------------------- |
| [`D`]               | Dream (txt2img) tool keyboard shortcut                   | ![](./images/manual/dreamtool.png)        |
| [`I`]               | img2img tool keyboard shortcut                           | ![](./images/manual/img2imgtool.png)      |
| [`M`]               | mask brush tool keyboard shortcut                        | ![](./images/manual/maskbrushtool.png)    |
| [`C`]               | color brush tool keyboard shortcut                       | ![](./images/manual/colorbrushtool.png)   |
| [`S`]               | marquee select tool keyboard shortcut                    | ![](./images/manual/selecttool.png)       |
| [`U`]               | image stamp/upload tool keyboard shortcut                | ![](./images/manual/stamptool.png)        |
| [`N`]               | interrogate tool keyboard shortcut                       | ![](./images/manual/interrogatetool.png)  |
| [`CTRL`]+[`Z`]      | Undo last action (same as History Palette "undo" button) | ![](./images/manual/undobutton.png)       |
| [`CTRL`]+[`Y`]      | Redo last action (same as History Palette "redo" button) | ![](./images/manual/redobutton.png)       |
| {mouse scrollwheel} | Changes the size of the cursor reticle                   | ![](./images/manual/cursorsizeslider.png) |

## Main Interface

![](./images/manual/maininterface.png)

The primary interface of openOutpaint is the _canvas_ identified by the grey checkerboard pattern, and is generally interacted with using the _reticle_ (also called _bounding box_ or _cursor_) shown as the white square displaying the current tool state and pixel size.

The dark green background color indicates the end of the canvas and dreamed/stamped images cannot be placed here.

"Camera controls" are accessed by holding the [`CTRL`] (or [`CMD`] on Mac) key and the mouse scrollwheel. Scrolling the wheel will zoom into and out of the canvas, and holding the wheel button in and dragging will pan the canvas.

The individual floating tool windows are discussed in greater detail below. All floating tool windows can be dragged and positioned wherever you'd like.

Slider controls can be single-clicked to turn them into a text input field if you'd rather enter a precise value manually.

Select controls feature text-searching if you'd rather just start typing the value you know you'd like.

## Reticle

| Rest state (synced/congruent)          | Rest state (undersize/sharpen)                        | Rest state (oversize/blur)                            | In progress                                |
| -------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------ |
| ![](./images/manual/reticleatrest.png) | ![](./images/manual/reticleatrestmismatchedsmall.png) | ![](./images/manual/reticleatrestmismatchedlarge.png) | ![](./images/manual/reticleinprogress.png) |

The reticle will leave behind a trail of marching ants whenever a time-consuming operation is being performed.

Right-clicking will clear the content of the layer directly beneath the reticle. This is an undoable option.

While a dream is in progress, the estimated completion is displayed at the top by way of completed percent, estimated seconds remaining, and a simple progress bar. The _Interrupt_ button will halt the dream at its current state.

When the dream completes, a set of new controls is displayed:  
![](./images/manual/dreamcontrols.png)

Some of these controls have shortcuts - mouse shortcuts will only function while the cursor is inside the dreamed region, which will turn the dream border red.

The controls and available shortcuts are detailed as follows:

| Button | Description                                                                                                                | Keyboard Shortcut | Mouse Shortcut     |
| ------ | -------------------------------------------------------------------------------------------------------------------------- | ----------------- | ------------------ |
| <      | Previous Image/Decrement Image Index                                                                                       | [`←`]             | (scrollwheel down) |
| X/Y    | Displays which image in batch you're currently viewing. Click this button to return to image 0 (unchanged or empty space). |                   |                    |
| >      | Next Image/Increment Image Index                                                                                           | [`→`]             | (scrollwheel up)   |
| +      | Request an additional batch of images                                                                                      | [`+`]             | (middle click)     |
| Y      | Approve the currently displayed image                                                                                      | [`↩`]             | (left click)       |
| N      | Reject the entire batch of images                                                                                          | [`ESC`]           | (right click)      |
| R      | Save the currently displayed image as a stampable resource                                                                 |                   |                    |
| S      | Save a copy of the currently displayed image (within the marching ants boundary box) to your computer                      |                   |                    |
| U      | Use the currently displayed image's seed for future dreams (hover over the button to view the seed)                        |                   |                    |

## openOutpaint Window

![](./images/manual/openoutpaintwindow.png)

### Main

- Clicking the _Gear Icon_ on the title bar will open a new window where you can set a preferred resolution (and eventually other meta-settings) which will be applied upon refreshing the page. Defaults to `2048x2048`  
  ![](./images/manual/canvassizewindow.png)

- The _Host_ input is where you can change the value of your A1111 webUI's local address. The indicator on the side will flyout with a connection status if hovered over, and clicking on the status indicator will force a connection status check.
  | connected | disconnected | api not enabled |
  | --- | --- | --- |
  | ![](./images/manual/connectedtohost.png) | ![](./images/manual/disconnectedfromhost.png) | ![](./images/manual/apinotenabled.png)

### Prompts

![](./images/manual/prompts.png)

- The _Prompt_ (top, green, `+` icon) field is where you prompt SD for your desired output. Defaults to `ocean floor scientific expedition, underwater wildlife`

- The _Negative Prompt_ (middle, red, `-` icon) field is where you enter negative details undesirable in your output. Defaults to `people, person, humans, human, divers, diver, glitch, error, text, watermark, bad quality, blurry`

- The _Styles_ selector (bottom, purple, bookshelf icon) allows you to optionally choose styles defined in `styles.csv` from your A1111 webUI installation. The list of these is updated when openOutpaint is started or refreshed. You can choose multiple styles to be applied by clicking as many styles as desired, or select "None" to have no prompted styling applied. You can also type in the field to search for a certain style.

- The large blue button on the right-hand side is the _prompt history_ panel. It keeps a local history of the prompts you've used this session, listed in positive/negative/style cells that can be clicked to quickly apply to the applicable prompt input. Prompt history is not saved between sessions.

![](./images/manual/prompthistory.png)

### Stable Diffusion Settings

![](./images/manual/stablediffusionsettings.png)

Most of the following fields are common to Stable Diffusion inherently and some understanding of how they operate is assumed.

- The _Model_ selector allows you to choose a SD model/checkpoint. The list of these is updated when openOutpaint is started or refreshed.

- The _Sampler_ selector allows you to choose your preferred SD sampler. The list of these is updated when openOutpaint is started or refreshed.

- The _Seed_ input allows you to set the seed value or leave it randomized. Defaults to `-1`

- The _Auto txt2img HRfix_ option will enable the `Hires. Fix` option exposed in A1111's txt2img interface, and set the firstpass height/width values to half of the reticle's size. For example, if your reticle is 768x768, the firstpass width/height would be set to 384. This option is really only intended for reticle sizes above 512, but feel free to play with it on smaller values if you'd like to. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#highres-fix) for more info.

- The _Sync cursor size_ option enforces parity between the Resolution slider in the Stable Diffusion settings and the Cursor Size sliders on the Dream and Img2Img tools when enabled. If disabled, the mouse scrollwheel will only affect the cursor size; Stable Diffusion's render settings become decoupled, allowing you to request a higher-resolution render in a small region as a sort of "alternative full-res inpainting" for example. If you've got incongruent reticle and render resolutions, the resolution indicators inside the reticle will display a smaller value for the mismatched render resolution, and color the reticle resolution green (if smaller than render resolution, resulting in a sharper output) or red (if larger, resulting in blurrier output). See [here](https://github.com/zero01101/openOutpaint/pull/64#issuecomment-1336159914) for further information and demonstration of decoupled resoultion and reticle size. Defaults to `enabled`

- The _Resolution_ slider controls the size of the Stable Diffusion resolution. Defaults to `512` and affects both width and height.

- The _Steps_ slider controls the sampling steps for the dream request. Defaults to `30`

- The _CFG Scale_ slider adjusts the classifier-free guidance value for the dream request. Defaults to `7`

- The _Batch Size_ slider adjusts how many images are dreamed in a single batch and is strongly dependent on your available VRAM. Defaults to `2`

- The _Iterations_ slider adjusts how many batches are performed sequentially. Defaults to `2`

- The _Mask blur_ input sets the `mask_blur` value for any img2img API requests. Defaults to `0`

- The _Smooth Rendering_ option isn't Stable Diffusion-specific - it controls the [CSS image-rendering property](https://developer.mozilla.org/en-US/docs/Web/CSS/image-rendering) if your browser supports it. See [MDN](https://developer.mozilla.org/en-US/docs/Games/Techniques/Crisp_pixel_art_look) for further information.

### Save/Upscaling

![](./images/manual/saveupscalingsettings.png)

- The _Save Canvas_ button will export the current state of your canvas, cropping to the boundaries of the dream.

- The _Choose Upscaler_ selector allows you to choose a preferred output upscaler.

- The _Upscale X_ slider allows you to set how much upscaling is performed. Defaults to `2`

- The _Upscale (might take a sec)_ button is **not lying**. This begins the upscaling process and downloads the resultant output when it's complete, and will most certainly take a bit to process through.

- The _Clear Canvas_ button operates as it claims and will clear out your canvas to a blank state. It does not delete existing layers, however.

### Debug Info

![](./images/manual/debuginfo.png)

You can see the values of your mouse position and the different values used for grid snapping and canvas offsets here, as well as any actively held mouse button. This is primarily useful for development purposes and won't be much use to end users.

- The _Reset to Defaults_ button will remove all locally-stored values and reset openOutpaint to a "factory default" state, and will run like it's the first time you've ever opened the page upon refresh.

- The version number and link simply take you to the [openOutpaint Github repo](https://github.com/zero01101/openOutpaint).

### Context Menu

The contents of this section change dependent on the tool being used. Each tool will have a context menu detail section relevant to its use.

## History Palette

![](./images/manual/historypalette.png)

This is a simple but functional history log. You can freely undo previous options and redo them with the buttons at the bottom of the palette window, the keyboard shortcuts, or simply clicking on a specific history entry in the log.

Note in the example image, step 6 is currently highlighted. Steps 7 and 8 are now considered in a "future" state, and any modifications to history at this point will negate their existence. For example, if a dream was placed and accepted on the canvas at this state, the history palette would change to the following and the two future-state "color brush draw" events are lost forever:  
![](./images/manual/modifiedhistory.png)

## Layers Palette

![](./images/manual/layerspalette.png)

Dream canvas layers can be managed here. Layer use is optional but _strongly recommended_ particularly for color sketch work.

Each layer (except the default bottom layer) has a trash can icon to delete the layer, and an eye icon to enable/disable layer visibility.

You can double-click a layer title to rename it if desired.

The controls on the bottom of the palette are as follows:

| Control          | Description                                                                       |
| ---------------- | --------------------------------------------------------------------------------- |
| New Layer        | Adds a new layer to the top of the stack                                          |
| Move Layer Up    | Moves the currently selected layer up one rung in the stack                       |
| Move Layer Down  | Moves the currently selected layer down one rung in the stack                     |
| Merge Layer Down | Merges the currently selected layer with the layer directly below it in the stack |
| Delete Layer     | Deletes the currently selected layer                                              |

## Toolbox

![](./images/manual/toolbox.png)

### Dream

![](./images/manual/dreamtool.png)

The bread-and-butter tool of openOutpaint, used for txt2img on blank space, outpainting, and masked inpainting.

- Click on an empty area of the canvas to request a new dream (equivalent to txt2img)
- Including a section of the previously generated image will begin the outpainting process, dreaming new details against the context of the existing image

This tool will generate white marching ants while an active dream processing operation is in progress.

You can queue as many dreams to be processed as you'd like. Queued dreams can be canceled before processing, and their unprocessed regions are displayed in blue marching ants.

![](./images/manual/dreamqueueing.png)

You can also drag an arbitrary reticle to create a custom region dream. You may need to enable the HRfix option depending on the size of your region. Once the rectangle is drawn, left-click while the cursor is inside the region (the border will turn red) to confirm the region, or right-click anywhere to cancel the custom reticle.

![](./images/manual/arbitraryreticle.gif)

**Dream Context Menu**

![](./images/manual/dreamcontext.png)

- _Cursor Size_: adjusts the openOutpaint reticle size (and Stable Diffusion resolution _if Sync cursor size_ is enabled).
- _Snap to Grid_: enables or disables grid snapping for reticle placement
- _Invert Mask_: enables or disables A1111 mask inversion - _red_ masks have their contents mutated, while _blue_ masks have their contents preserved. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#masking-mode) for further details.
- _Keep Unmasked_: mainly useful for unsynced resolution/cursor size scenarios with cursor sizes much larger than the render resolution, to increase inference knowledge of surrounding area - however, this brought the side effect of lowering the resolution of the entire targeted region, as Stable Diffusion was, in essence, working with an image downscaled to the resolution slider value, regardless of the cursor size. This option employs replacement of unmasked pixels with the original resolution content after dream completion. See [here](https://github.com/zero01101/openOutpaint/issues/99) for more context and information.
- _Keep Unmasked Blur_: sets the pixel width of a Gaussian blur over the border of mask brushed inpaint regions and surrounding unmasked dream. Only available if "Keep Unmasked" is enabled.
- _Overmask Px_: programmatically adds x pixels of semi-random mask blotching over image boundary edges to attempt to increase coherence and camouflage seams - please see [this discussion](https://github.com/zero01101/openOutpaint/discussions/27) for further information.

### Img2Img

![](./images/manual/img2imgtool.png)

This tool allows for img2img functionality against existing dreams.

Note that including "empty" space within an img2img reticle target will result in flat black.

This tool will generate white marching ants while an operation is in progress.

Just like the Dream tool, you can queue as many instances as you'd like, and draw arbitrary reticle rectangle regions.

_[PROTIP](https://doomwiki.org/wiki/Protip_meme): try leaving your prompt completely empty, enable "Invert Mask", and use img2img over an existing dream section to get "variations" of the existing content_

**Img2Img Context Menu**

![](./images/manual/img2imgcontext.png)

- _Cursor Size_: adjusts the openOutpaint reticle size
- _Snap to Grid_: enables or disables grid snapping for reticle placement
- _Invert Mask_: enables or disables A1111 mask inversion - _red_ masks have their contents mutated, while _blue_ masks have their contents preserved. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#masking-mode) for further details. **_If you are using img2img over a color brush sketch with "affect mask" enabled, disable this option._**
- _Keep Unmasked_: mainly useful for unsynced resolution/cursor size scenarios with cursor sizes much larger than the render resolution, to increase inference knowledge of surrounding area - however, this brought the side effect of lowering the resolution of the entire targeted region, as Stable Diffusion was, in essence, working with an image downscaled to the resolution slider value, regardless of the cursor size. This option employs replacement of unmasked pixels with the original resolution content after dream completion. See [here](https://github.com/zero01101/openOutpaint/issues/99) for more context and information.
- _Keep Unmasked Blur_: sets the pixel width of a Gaussian blur over the border of mask brushed inpaint regions and surrounding unmasked dream. Only available if "Keep Unmasked" is enabled.
- _Inpaint Full Resolution_: enables or disables A1111 full resolution inpainting - see [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#inpaint-at-full-resolution) for further details.
- _Denoising Strength_: sets the A1111 img2img denoising strength value
- _Border Mask Gradient_: applies a soft gradient to the border mask if applied
- _Keep Border Size_: if set greater than 0, this prevents the content of the image _X_ pixels away from the image edge from being modified.

### Mask Brush

![](./images/manual/maskbrushtool.png)

This tool allows you to paint masks over regions of your image that you want to prepare for modification while leaving the rest of the image alone, or vice versa if you use mask inversion.

This tool does not use the common reticle cursor, but instead uses a "blob".

You can erase painted masks using the right-click mouse button.

Please note that mask brush actions are not "historical" items and will not appear in the history palette.

**Mask Brush Context Menu**

![](./images/manual/maskbrushcontext.png)

- _Brush Size_: adjusts the size of the brush blob, can also be controlled using mousewheel scrolling
- _Brush Opacity_: adjusts the opacity of the painted brushstrokes, which can affect resultant output
- _Brush Blur_: adjusts the edge blurring of the painted brushstrokes, which can affect resultant output
- _Clear_ button: clears all painted mask brushstrokes
- _Preview_ button: causes painted masks to become opaque white for easier visibility

### Color Brush

![](./images/manual/colorbrushtool.png)

This tool allows you to sketch new images, practically exclusively for later use with the img2img tool.

This tool does not use the common reticle cursor, but instead uses a "blob".

It is _strongly recommended_ to use this tool on new layers, as right-click erasing will affect any dreamed images - the sketch and dream exist within the same [canvas context](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D).

Please note that while color brush actions are "historical" and can be undone, if the "Affect Mask" option is enabled the resultant masks will _not_ be undone. Manually erasing a color brush sketch _will_ however also erase the generated mask.

**Color Brush Context Menu**

![](./images/manual/colorbrushcontext.png)

- _Affect Mask_: this option enables or disables the automatic generation of brushed mask to match the sketch. Unless you're legitimately an mspaint deity, you'll almost certainly want to leave this option turned on.
- _Brush Size_: adjusts the size of the brush blob, can also be controlled using mousewheel scrolling
- _Brush Opacity_: adjusts the opacity of the painted brushstrokes, which can affect resultant output
- _Brush Blur_: adjusts the edge blurring of the painted brushstrokes, which can affect resultant output
- _Untitled Big Color Button_: allows you to select a new color to paint with
- _Eyedropper_: allows you to select a color from the existing canvas

### Marquee Select

![](./images/manual/selecttool.png)

This tool allows you to select an arbitrary portion of the output canvas. The selection can be moved, scaled, saved, or deleted as desired.

- Move the selection by simply dragging within the selected region
- Scale the selection by dragging one of the corner boxes
- Delete the selection with the [`DEL`] key

This tool does not use the common reticle cursor, but instead uses a crosshair.

**Marquee Select Context Menu**

![](./images/manual/selectcontext.png)

- _Snap to Grid_: enables or disables grid snapping for crosshair placement and selection movement/scaling
- _Keep Aspect Ratio_: if enabled, constrains any scaling of the selection to match the original selection's aspect ratio. If disabled, you can squash and stretch that thing however you'd like to.
- _Use Clipboard_: will be disabled entirely if unsupported by your browser's privacy/security settings. Allows you to copy selected region to your system clipboard using [`CTRL`]+[`C`].
- _Save_ button: downloads the selected region as a .png to your computer
- _Resource_ button: adds the selected region as a stampable resource

### Stamp

![](./images/manual/stamptool.png)

This tool allows you to stamp resources which can be imported from arbitrary images already on your computer, selections made by the Marquee Select tool, or individual dreams presented in a prior batch.

A selected image can be unselected either by clicking it again in the resource browser, or simply right-clicking on the canvas.

Resources are preserved between sessions in browser [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) storage.

This tool does not use the common reticle cursor, but instead uses a crosshair and stamp preview.

**Stamp Context Menu**

![](./images/manual/stampcontext.png)

- _Snap to Grid_: enables or disables grid snapping for crosshair placement
- _Resource Browser_: the current resources available for stamping. Click a resource to select it, click it again to unselect it. Double-click the title to rename.
  - Hovering the mouse cursor over a resource will display a preview of the image
  - The _Download_ icon allows you to save a local copy of the resource
  - The _Trash Can_ icon removes the resources from the browser
- _Upload Image_: opens a file selection browser and allows you to upload images directly into the Resource Browser. Lots of fun with transparent PNGs.

### Interrogate

![](./images/manual/interrogatetool.png)

This tool will send the image region under the reticle to the CLIP interrogation endpoint exposed in A1111 webUI, and offer you the option to replace your current prompt with its resultant output.

This tool will generate green marching ants while an operation is in progress.

**Interrogate Context Menu**

![](./images/manual/interrogatecontext.png)

- _Cursor Size_: adjusts the openOutpaint reticle size
- _Snap to Grid_: enables or disables grid snapping for reticle placement
