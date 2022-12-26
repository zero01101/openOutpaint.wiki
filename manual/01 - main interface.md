## Main Interface

![](../images/manual/maininterface.png)

The primary interface of openOutpaint is the _canvas_ identified by the grey checkerboard pattern, and is generally interacted with using the _reticle_ (also called _bounding box_ or _cursor_) shown as the white square displaying the current tool state and pixel size.

The dark green background color indicates the end of the canvas and dreamed/stamped images cannot be placed here.

"Camera controls" are accessed by holding the [`CTRL`] (or [`CMD`] on Mac) key and the mouse scrollwheel. Scrolling the wheel will zoom into and out of the canvas, and holding the wheel button in and dragging will pan the canvas.

The individual floating tool windows are discussed in greater detail below. All floating tool windows can be dragged and positioned wherever you'd like.

Slider controls can be single-clicked to turn them into a text input field if you'd rather enter a precise value manually.

Select controls feature text-searching if you'd rather just start typing the value you know you'd like.

## Reticle

| Rest state (synced/congruent)           | Rest state (undersize/sharpen)                         | Rest state (oversize/blur)                             | In progress                                 |
| --------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------- |
| ![](../images/manual/reticleatrest.png) | ![](../images/manual/reticleatrestmismatchedsmall.png) | ![](../images/manual/reticleatrestmismatchedlarge.png) | ![](../images/manual/reticleinprogress.png) |

The reticle will leave behind a trail of marching ants whenever a time-consuming operation is being performed.

Right-clicking will clear the content of the layer directly beneath the reticle. This is an undoable option.

While a dream is in progress, the estimated completion is displayed at the top by way of completed percent, estimated seconds remaining, and a simple progress bar. The _Interrupt_ button will halt the dream at its current state.

When the dream completes, a set of new controls is displayed:  
![](../images/manual/dreamcontrols.png)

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

![](../images/manual/openoutpaintwindow.png)

### Main

- Clicking the _Gear Icon_ on the title bar will open a new window where you can set a preferred resolution (and eventually other meta-settings) which will be applied upon refreshing the page. Defaults to `2048x2048`  
  ![](../images/manual/canvassizewindow.png)

- The _Host_ input is where you can change the value of your A1111 webUI's local address. The indicator on the side will flyout with a connection status if hovered over, and clicking on the status indicator will force a connection status check.
  | connected | disconnected | api not enabled |
  | --- | --- | --- |
  | ![](../images/manual/connectedtohost.png) | ![](../images/manual/disconnectedfromhost.png) | ![](../images/manual/apinotenabled.png)

### Prompts

![](../images/manual/prompts.png)

- Prompt fields will expand after being clicked to give you more room to type. The reticle will turn blue while the prompt inputs are active. You can return to normal reticle operation by simply clicking on the canvas or outside of a prompt input.

- The _Prompt_ (top, green, `+` icon) field is where you prompt SD for your desired output. Defaults to `ocean floor scientific expedition, underwater wildlife`

- The _Negative Prompt_ (middle, red, `-` icon) field is where you enter negative details undesirable in your output. Defaults to `people, person, humans, human, divers, diver, glitch, error, text, watermark, bad quality, blurry`

- The _Styles_ selector (bottom, purple, bookshelf icon) allows you to optionally choose styles defined in `styles.csv` from your A1111 webUI installation. The list of these is updated when openOutpaint is started or refreshed. You can choose multiple styles to be applied by clicking as many styles as desired, or select "None" to have no prompted styling applied. You can also type in the field to search for a certain style.

- The large blue button on the right-hand side is the _prompt history_ panel. It keeps a local history of the prompts you've used this session, listed in positive/negative/style cells that can be clicked to quickly apply to the applicable prompt input. Prompt history is not saved between sessions.

![](../images/manual/prompthistory.png)

### Stable Diffusion Settings

![](../images/manual/stablediffusionsettings.png)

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

- The _Smooth Rendering_ option isn't Stable Diffusion-specific - it controls the [CSS image-rendering property](https://developer.mozilla.org/en-US/docs/Web/CS../image-rendering) if your browser supports it. See [MDN](https://developer.mozilla.org/en-US/docs/Games/Techniques/Crisp_pixel_art_look) for further information.

### Save/Upscaling

![](../images/manual/saveupscalingsettings.png)

- The _Save Canvas_ button will export the current state of your canvas, cropping to the boundaries of the dream.

- The _Choose Upscaler_ selector allows you to choose a preferred output upscaler.

- The _Upscale X_ slider allows you to set how much upscaling is performed. Defaults to `2`

- The _Upscale (might take a sec)_ button is **not lying**. This begins the upscaling process and downloads the resultant output when it's complete, and will most certainly take a bit to process through.

- The _Clear Canvas_ button operates as it claims and will clear out your canvas to a blank state. It does not delete existing layers, however.

### Debug Info

![](../images/manual/debuginfo.png)

You can see the values of your mouse position and the different values used for grid snapping and canvas offsets here, as well as any actively held mouse button. This is primarily useful for development purposes and won't be much use to end users.

- The _Reset to Defaults_ button will remove all locally-stored values and reset openOutpaint to a "factory default" state, and will run like it's the first time you've ever opened the page upon refresh.

- The version number and link simply take you to the [openOutpaint Github repo](https://github.com/zero01101/openOutpaint).

### Context Menu

The contents of this section change dependent on the tool being used. Each tool will have a context menu detail section relevant to its use.
