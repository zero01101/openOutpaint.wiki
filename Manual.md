# openOutpaint Usage Manual

Current against: v0.0.9.6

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

The primary interface of openOutpaint is the _canvas_ identified by the grey checkerboard pattern, and is interacted with using the _reticle_ (also called _bounding box_ or _cursor_) shown as the white square displaying the current tool state and pixel size.

The dark green background color indicates the end of the canvas and dreamed/stamped images cannot be placed here. You can pan the canvas around by dragging the canvas while holding down the middle mouse button/scrollwheel. You can also zoom in/out of the canvas by holding [`CTRL`] (or [`CMD`] on Mac) and rotating your mouse scrollwheel.

The individual floating tool windows are discussed in greater detail below. All floating tool windows may be dragged and positioned wherever you'd like.

Slider controls may be single-clicked to turn them into a text input field if you'd rather enter a precise value manually.

Select controls feature text-searching if you'd rather just start typing the value you know you'd like.

## Reticle

| Rest state                             | In progress                                |
| -------------------------------------- | ------------------------------------------ |
| ![](./images/manual/reticleatrest.png) | ![](./images/manual/reticleinprogress.png) |

The reticle will leave behind a trail of marching ants whenever a time-consuming operation is being performed.

Right-clicking will clear the content of the layer directly beneath the reticle. This is an undoable option.

While a dream is in progress, the estimated completion is displayed at the top by way of completed percent, estimated seconds remaining, and a simple progress bar.

The _Interrupt_ button will halt the dream at its current state.

When the dream completes, a set of new controls is displayed:  
![](./images/manual/dreamcontrols.png)

The controls and available keyboard shortcuts are detailed as follows:

| Button | Description                                                                                                                | Keyboard Shortcut |
| ------ | -------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| <      | Previous Image                                                                                                             | [`←`]             |
| X/Y    | Displays which image in batch you're currently viewing. Click this button to return to image 0 (unchanged or empty space). |                   |
| >      | Next Image                                                                                                                 | [`→`]             |
| +      | Request an additional batch of images                                                                                      | [`+`]             |
| Y      | Approve the currently displayed image                                                                                      | [`↩`]             |
| N      | Reject the entire batch of images                                                                                          | [`ESC`]           |
| R      | Save the currently displayed image as a stampable resource                                                                 |                   |
| S      | Save a copy of the currently displayed image to your computer                                                              |                   |

## openOutpaint Window

![](./images/manual/openoutpaintwindow.png)

### Main

- Clicking the _Gear Icon_ on the title bar will open a new window where you can set a preferred resolution (and eventually other meta-settings) which will be applied upon refreshing the page. Defaults to `2048x2048`  
  ![](./images/manual/canvassizewindow.png)

- The _Host_ input is where you may change the value of your A1111 webUI's local address. The indicator on the side will flyout with a connection status if hovered over, and clicking on the status indicator will force a connection status check.
  | connected | disconnected | api not enabled |
  | --- | --- | --- |
  | ![](./images/manual/connectedtohost.png) | ![](./images/manual/disconnectedfromhost.png) | ![](./images/manual/apinotenabled.png)

### Prompts

![](./images/manual/prompts.png)

- The _Prompt_ field is where you prompt SD for your desired output. Defaults to `ocean floor scientific expedition, underwater wildlife`

- The _Negative Prompt_ field is where you enter negative details undesirable in your output. Defaults to `people, person, humans, human, divers, diver, glitch, error, text, watermark, bad quality, blurry`

- The _Styles_ selector allows you to optionally choose styles defined in `styles.csv` from your A1111 webUI installation. The list of these is updated when openOutpaint is started or refreshed. You can choose multiple styles to be applied by clicking as many styles as desired, or select "None" to have no prompted styling applied. You can also type in the field to search for a certain style.

### Stable Diffusion Settings

![](./images/manual/stablediffusionsettings.png)

The following fields are common to Stable Diffusion inherently and some understanding of how they operate is assumed.

- The _Model_ selector allows you to choose a SD model/checkpoint. The list of these is updated when openOutpaint is started or refreshed.

- The _Sampler_ selector allows you to choose your preferred SD sampler. The list of these is updated when openOutpaint is started or refreshed.

- The _Seed_ input allows you to set the seed value or leave it randomized. Defaults to `-1`

- The _Auto txt2img HRfix_ option will enable the `Hires. Fix` option exposed in A1111's txt2img interface, and set the firstpass height/width values to half of the reticle's size. For example, if your reticle is 768x768, the firstpass width/height would be set to 384. This option is really only intended for reticle sizes above 512, but feel free to play with it on smaller values if you'd like to. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#highres-fix) for more info.

- The _Resolution_ slider controls the size of the reticle. Note that it is decoupled from SD's output resolution, meaning a 1024 resolution on your cursor will still be requesting a 512x512 dream from SD by default. Defaults to `512`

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

This tool will generate white marching ants while an operation is in progress.

**Dream Context Menu**

![](./images/manual/dreamcontext.png)

- _Cursor Size_: adjusts the openOutpaint reticle size
- _Snap to Grid_: enables or disables grid snapping for reticle placement
- _Invert Mask_: enables or disables A1111 mask inversion - _red_ masks have their contents mutated, while _blue_ masks have their contents preserved. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#masking-mode) for further details.
- _Overmask Px_: programmatically adds x pixels of semi-random mask blotching over image boundary edges to attempt to increase coherence and camouflage seams - please see [this discussion](https://github.com/zero01101/openOutpaint/discussions/27) for further information.

### Img2Img

![](./images/manual/img2imgtool.png)

This tool allows for img2img functionality against existing dreams.

Note that including "empty" space within an img2img reticle target will result in flat black.

This tool will generate white marching ants while an operation is in progress.

_PROTIP: try leaving your prompt completely empty, enable "Invert Mask", and use img2img over an existing dream section to get "variations" of the existing content_

**Img2Img Context Menu**

![](./images/manual/img2imgcontext.png)

- _Cursor Size_: adjusts the openOutpaint reticle size
- _Snap to Grid_: enables or disables grid snapping for reticle placement
- _Invert Mask_: enables or disables A1111 mask inversion - _red_ masks have their contents mutated, while _blue_ masks have their contents preserved. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#masking-mode) for further details. _If you are using img2img over a color brush sketch with the affect mask option enabled, disable this option._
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

This tool allows you to select an arbitrary portion of the output canvas. The selection may be moved, scaled, saved, or deleted as desired.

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

Resources are preserved between sessions in browser localstorage.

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
