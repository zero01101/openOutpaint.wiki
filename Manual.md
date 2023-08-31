# openOutpaint Usage Manual

Current against: v.20230831.x

## Nearly universal controls

| Shortcut Key        | Description                                                                                        | Tool Image                                |
| ------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------- |
| [`D`]               | Dream (txt2img) tool keyboard shortcut                                                             | ![](./images/manual/dreamtool.png)        |
| [`I`]               | img2img tool keyboard shortcut                                                                     | ![](./images/manual/img2imgtool.png)      |
| [`M`]               | mask brush tool keyboard shortcut                                                                  | ![](./images/manual/maskbrushtool.png)    |
| [`C`]               | color brush tool keyboard shortcut                                                                 | ![](./images/manual/colorbrushtool.png)   |
| [`S`]               | marquee select tool keyboard shortcut                                                              | ![](./images/manual/selecttool.png)       |
| [`U`]               | image stamp/upload tool keyboard shortcut                                                          | ![](./images/manual/stamptool.png)        |
| [`N`]               | interrogate tool keyboard shortcut                                                                 | ![](./images/manual/interrogatetool.png)  |
| [`DEL`]             | Clears painted/brushed masks                                                                       | ![](./images/manual/clearbutton.png)      |
| [`CTRL`]+[`Z`]      | Undo last action (same as History Palette "undo" button)                                           | ![](./images/manual/undobutton.png)       |
| [`CTRL`]+[`Y`]      | Redo last action (same as History Palette "redo" button)                                           | ![](./images/manual/redobutton.png)       |
| {mouse scrollwheel} | Changes the size of the cursor reticle/mask brush - text changes to "brush size" for brushed tools | ![](./images/manual/cursorsizeslider.png) |

## Requirements

As we rely on AUTOMATIC1111 webUI for all Stable Diffusion operations, openOutpaint carries largely identical requirements to A1111 webUI. An RTX-series GPU is recommended. You will also need a Stable Diffusion model specifically aware of inpainting. [RunwayML's 1.5 inpainting model](https://huggingface.co/runwayml/stable-diffusion-inpainting) and [StabilityAI's 2.0 inpainting model](https://huggingface.co/stabilityai/stable-diffusion-2-inpainting/tree/main) are _strongly_ recommended for base usage - the [ControlNet in/outpainting](#extensions) extension functionality allows you to use _ANY_ SD1.x model, inpainting or not.

## webUI Launch Script / COMMANDLINE_ARGS

openOutpaint relies on the API exposed optionally by AUTOMATIC1111 webUI. To enable the API, you'll need to modify your `webui-user.bat` or `webui-user.sh` file in your A1111 webUI installation directory. Open the script appropriate to your operating system in any text editor, and locate the line containing COMMANDLINE_ARGS. If the script has commented the line out using a # character at the beginning of the line, remove that character to uncomment the line (e.g. `webui-user.sh`). Add the `--api` and `--cors-allow-origins=http://127.0.0.1:3456` flags (replacing the address in cors-allow-origins to match any difference on your local environment, such as a changed port or entirely different IP address if using A1111/openOutpaint over a LAN.)

Example modifications:

| webui-user.sh                        | webui-user.bat                        |
| ------------------------------------ | ------------------------------------- |
| ![](./images/manual/webuiusersh.png) | ![](./images/manual/webuiuserbat.png) |

The flag `--gradio-debug` disables the API routes necessary for image generation and using it is incompatible with openOutpaint. Please remove it from your COMMANDLINE_ARGS before using openOutpaint, if applicable.

## openOutpaint Launch Script

openOutpaint comes with a very simple launch script for Windows (`openOutpaint.bat`) and Linux/Mac (`openOutpaint.sh`). Once A1111's webUI has been launched and is available in your browser, you can run the appropriate openOutpaint launch script to spin up a minimal Python webserver, hosting openOutpaint on your localhost address on port 3456. You can alter the openOutpaint launch script to change the port if desired.

The Windows launch script explicitly binds openOutpaint to address 0.0.0.0 to avoid inadvertantly binding to an IPv6 address.

## AUTOMATIC1111 webUI Extension

[openOutpaint is now available as a native A1111 extension](https://github.com/zero01101/openOutpaint-webUI-extension) directly from within webUI. Simply open the "Extensions" tab, open the "Available" subtab, and click the "Load From" button with the default index URL value. openOutpaint should appear in the list of available extensions you can install directly into webUI. Doing so will allow you to remove the `--cors-allow-origins` flag from your webui-user launch script, but does still require the `--api` flag to be set. You can also enable the `--lock-oo-submodule` flag to prevent the extension from updating the main openOutpaint component as of [d903006](https://github.com/zero01101/openOutpaint-webUI-extension/commit/d903006a96121c649a00fa0abf676eda712ae254) in the event that you wish to checkout and use a particular revision.

## Main Interface

![](./images/manual/maininterface.png)

The primary interface of openOutpaint is the _canvas_ identified by the grey checkerboard pattern, and is generally interacted with using the _reticle_ (also called _bounding box_ or _cursor_) shown as the white square displaying the current tool state and pixel size.

The dark green background color indicates the end of the canvas and dreamed/stamped images cannot be placed here.

"Camera controls" are accessed by holding the [`CTRL`] key and the mouse scrollwheel (or equivalent touchpad gesture). Scrolling the wheel will zoom into and out of the canvas, and holding the wheel button in and dragging will pan the canvas. You can also use [`CTRL`]+left-click to drag the canvas if you don't have a physical scrollwheel.

The individual floating tool windows are discussed in greater detail below. All floating tool windows can be dragged and positioned wherever you'd like.

Slider controls can be single-clicked to turn them into a text input field if you'd rather enter a precise value manually.

Select controls feature text-searching if you'd rather just start typing the value you know you'd like.

Buttons in the context menus operate like toggle switches or checkboxes. Icons are generally white if disabled, or purple if enabled, except for the invert mask button.

## Expandable Canvas

![](./images/manual/expando.gif)

If you find yourself running out of room on your canvas, you can easily expand it effectively infinitely with the "arrow" buttons found on each border of the canvas and the dark green background. Clicking the arrow will request confirmation and input for how many pixels you'd like to expand the canvas. You can also hold [`CTRL`] and click to expand the default or last-used pixel amount without the confirmation. Canvas expansion is _not_ an undoable action.

## Reticle

| Rest state (synced/congruent)          | Rest state (undersize/sharpen)                        | Rest state (oversize/blur)                            | Operation in progress                      | Unfocused/Settings Menu in use            |
| -------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------ | ----------------------------------------- |
| ![](./images/manual/reticleatrest.png) | ![](./images/manual/reticleatrestmismatchedsmall.png) | ![](./images/manual/reticleatrestmismatchedlarge.png) | ![](./images/manual/reticleinprogress.png) | ![](./images/manual/reticleunfocused.png) |

The reticle will turn a shade of soft blue when "unfocused" and you're interacting with a setting or option, for example changing your prompt. You can simply click on the canvas to "refocus" the reticle which will return it to a white color.

The reticle will leave behind a trail of marching ants whenever a time-consuming operation is being performed.

Right-clicking will clear the content of the layer directly beneath the reticle. This is an undoable option.

While a dream is in progress, the estimated completion is displayed at the top by way of completed percent, estimated seconds remaining, and a simple progress bar. The _Interrupt_ button will halt the dream at its current state.

When the dream completes, a set of new controls is displayed:  
![](./images/manual/dreamcontrols.png)

Some of these controls have shortcuts - mouse shortcuts will only function while the cursor is inside the dreamed region, which will turn the dream border red.

The controls and available shortcuts are detailed as follows:

| Button | Description                                                                                                                | Keyboard Shortcut | Mouse Shortcut |
| ------ | -------------------------------------------------------------------------------------------------------------------------- | ----------------- | -------------- |
| <      | Previous Image/Decrement Image Index                                                                                       | [`←`]             | (scroll down)  |
| X/Y (index)   | Displays which image in batch you're currently viewing. Click this button to return to image 0 (unchanged or empty space). |                   |                |
| >      | Next Image/Increment Image Index                                                                                           | [`→`]             | (scroll up)    |
| +      | Request an additional batch of images                                                                                      | [`+`]             | (middle click) |
| -      | Remove the currently displayed image from the batch                                                                        | [`-`]             | (right click)  |
| Y      | Approve the currently displayed image                                                                                      | [`↩`]             | (left click)   |
| N      | Reject the entire batch of images                                                                                          | [`ESC`]           |                |
| R      | Save the currently displayed image as a stampable resource                                                                 |                   |                |
| S      | Save a copy of the currently displayed image (within the marching ants boundary box) to your computer                      |                   |                |
| U      | Use the currently displayed image's seed for future dreams (hover over the button to view the seed)                        |                   |                |
| *      | Marks the currently displayed image as a favorite - hold [`SHIFT`] to only view favorited dreams while scrolling around results. | [`*`] | |

Favorited images will be displayed with an asterisk in the X/Y (index) button.  
![](./images/manual/favoriteddream.png)

## openOutpaint Window

![](./images/manual/openoutpaintwindow.png)

### Main

#### Gear

- Clicking the _Gear Icon_ on the title bar will open a modal window where you can modify various settings. Options with textbox inputs require a refresh to apply.

![](./images/manual/settingswindow.png)

- _Canvas Size_: sets the size of the paintable canvas in pixels; defaults to `2048x2048`
- _Max Steps_: sets the maximum value of the SD settings "steps" slider; defaults to `70`
- _CFG minmax_: sets the minimum and maximum of classifier-free guidance scaling range. Defaults to min `1`, max `30`
  - You can set a negative value in the min field, but it breaks the slider. You can still manually type in a value, however. I don't know if that's a bug or just "well don't do that".
- _Lie to HRfix_: since openOutpaint expects an image that fills the reticle, and HRfix now expects an initial resolution and an upscaling factor, this option _divides_ the bounding box resolution by the value set in Stable Diffusion settings -> HRfix Scale, and sends that new divided value to the API as the "desired resolution", along with the scale factor. Defaults to `enabled`
  - For example, a 1024x1024 reticle with HRfix scale factor set to 2 will send the API a request for a 512x512 image, upscaled 2x. openOutpaint will then receive an image of 1024x1024 in response.
  - A 512x512 reticle with the HRfix scale factor mistakenly left on 4 will send the API a request for a 128x128 image, upscaled 4x. This will almost undoubtedly look horrible.
  - An upscaling factor of 1x will will result in no change to the resolution, but it does... something to the image, and it's generally unpleasant.
- _New Layer per Dream_: automatically creates a new layer for each dream or img2img operation performed if enabled
- _Smooth Rendering_: controls the [CSS image-rendering property](https://developer.mozilla.org/en-US/docs/Web/CSS/image-rendering) if your browser supports it. See [MDN](https://developer.mozilla.org/en-US/docs/Games/Techniques/Crisp_pixel_art_look) for further information.
- _+ Button Updates Prompt_: if disabled, the [`+`] button will use the same prompt values that the original dream request featured. Enabling this option re-inspects the prompt fields each time [`+`] is clicked
- _Jumpt to 1st New on +_: if enabled, jumps to the first new image returned from webUI after [`+`] is clicked instead of remaining on the image currently being considered

---

- The _Workspaces_ section at the very top of the main menu options allows you to save/load/import/export sessions, including layers, history, canvas size, etc.  Think of it like a savestate or snapshot of your current progress.  After making any change to the `Default` empty canvas, clicking the "save workspace" button will present an input dialog for the new workspace's save name, which leaves the `Default` worksppace unaffected.  
  - Clicking the "..." button presents additional options. Left-to-right:
    - Save Workspace
    - Rename Workspace
    - Show/Hide additional options
    - Export Workspace
    - Import Workspace 
    - Delete Workspace (unavailable on _Default_)  
    
    ![](./images/manual/workspaces.png)

- The _Host_ input is where you can change the value of your A1111 webUI's local address. The indicator on the side will flyout with a connection status if hovered over, and clicking on the status indicator will force a connection status check.
  | connected | disconnected | API not enabled | CORS issue |
  | --- | --- | --- | --- |
  | ![](./images/manual/connectedtohost.png) | ![](./images/manual/disconnectedfromhost.png) | ![](./images/manual/apinotenabled.png) | ![](./images/manual/corsissue.png) |

  - If using openOutpaint as a webUI extension, modifying the host field will be disabled by default, and the value will be automatically set with the address used to access webUI:  
     ![](./images/manual/extensiondisabledhost.png)
  - You can double-click the disabled field to force-enable editing, and will be prompted to confirm:  
    ![](./images/manual/extensionhostoverride.png)

### Prompts

![](./images/manual/prompts.png)

- Prompt fields will expand after being clicked to give you more room to type. The reticle will turn blue while the prompt inputs are active. You can return to normal reticle operation by simply clicking on the canvas or outside of a prompt input.

- The _Prompt_ (top, green, `+` icon) field is where you prompt SD for your desired output. Defaults to `ocean floor scientific expedition, underwater wildlife`

- The _Negative Prompt_ (middle, red, `-` icon) field is where you enter negative details undesirable in your output. Defaults to `people, person, humans, human, divers, diver, glitch, error, text, watermark, bad quality, blurry`

- The _Styles_ selector (bottom, purple, bookshelf icon) allows you to optionally choose styles defined in `styles.csv` from your A1111 webUI installation. The list of these is updated when openOutpaint is started or refreshed. You can choose multiple styles to be applied by clicking as many styles as desired, or select "None" to have no prompted styling applied. You can also type in the field to search for a certain style.

- The large blue button on the right-hand side is the _prompt history_ panel. It keeps a local history of the prompts you've used this session, listed in positive/negative/style cells that can be clicked to quickly apply to the applicable prompt input. Prompt history is not saved between sessions.

![](./images/manual/prompthistory.png)

### Stable Diffusion Settings

![](./images/manual/stablediffusionsettings.png)

Most of the following fields are common to Stable Diffusion inherently and some understanding of how they operate is assumed.

- The _Model_ selector allows you to choose a SD model/checkpoint. The list of these is updated when openOutpaint is started or refreshed. The model will be highlighted in green if "inpainting" is detected in the file name, or red if not. This is genuinely how A1111 webUI determines inpainting models too. [Not](https://github.com/AUTOMATIC1111/stable-diffusion-webui/blob/311354c0bb8930ea939d6aa6b3edd50c69301320/modules/sd_hijack_inpainting.py#L322-L325) [kidding](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#inpainting-model), [seriously](http://www.hrwiki.org/wiki/Seriously).
  - The _Refresh Models_ button to the right of the selector will request an updated list of models from A1111 webUI in the event that they've changed; e.g. you've just made a new checkpoint merge.

- The _Sampler_ selector allows you to choose your preferred SD sampler. The list of these is updated when openOutpaint is started or refreshed.

- The _Seed_ input allows you to set the seed value or leave it randomized. Defaults to `-1`

- The _Lora_ selector allows you to choose one (or more) loras to apply to your prompt.  This is exceptionally remedial and simply adds the appropriate `<lora:loraname:strength>` syntax to the prompt for each lora selected, with a default strength of 1.

- The _Enable Refiner_ checkbox does as it says and adds the refiner options to the request, as well as enabling the related options: 
  - _Refiner Model_: select a refiner model to switch to
  - _Refiner Switch At_: set the percentage at which point in the diffusion stage the refiner is passed the noisy latents

---

#### HRfix

HRfix has a few caveats when being used with openOutpaint or even with inpainting models in general, including but not limited to the following:

- [latent scalers don't work at all with inpainting models](https://github.com/AUTOMATIC1111/stable-diffusion-webui/issues/6281), and return unusably glitchy output with "portrait" non-square aspect ratios
- non-square output aspect ratios don't work at all with inpainting models and simply crash with a torch runtime error regarding tensor dimension size mismatches.
- openOutpaint can't exactly do bonkers things like firstpass 256x1024, resize to 1280x640 and probably never will
- versions of webUI prior to [ef27a18](https://github.com/AUTOMATIC1111/stable-diffusion-webui/commit/ef27a18b6b7cb1a8eebdc9b2e88d25baf2c2414d) use an entirely different implementation and openOutpaint will fallback to a reduced functionality set (simply provide half the reticle's width/height as firstpass dimensions) to allow for some compatibility with outdated installations of webUI.

With that in mind, if you're trying to do something particularly complex requiring HRfix, it's probably going to be best served within the webUI txt2img interface directly as there's no in/outpainting involved in the first place, and then using the "send to openOutpaint" button to continue with the output from there (if using the extension). If you're going to make use of the HRfix functions within openOutpaint, you may wish to swap to a non-inpainting model temporarily. Using the API's `override-settings` to specify a firstpass model is being considered for convenience, but has led to unexpected behavior due to it swapping back to the previous model _before_ upscaling.

- The _Apply txt2img HRfix_ option will enable the `Hires. Fix` option exposed in A1111's txt2img interface. This will simply ask Stable Diffusion to upscale the image by the value set in HRfix Scale, unless the [_Lie to HRfix_ settings option is enabled](#gear) - this option _divides_ the bounding box resolution by the value set in Stable Diffusion settings -> HRfix Scale, and sends that new divided value to the API as the "desired resolution", along with the scale factor. Intended primarily for generating in resolutions greater than what the currently in-use model was trained on. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#highres-fix) for more info.

- The _Square Firstpass Aspect_ enforces the firstpass size is a square aspect ratio and uses the larger of the width or height as the value. Very useful with _HRfix Autoscale Lock Px._ This option is unavailable if _Apply txt2img HRfix_ is not enabled.

- The _HRfix Scale_ slider sets the upscaling factor for the dream, or the _division_ factor for the requested resolution from Stable Diffusion if _Lie to HRfix_ is enabled, so the output resolution matches the size of the reticle. This option is unavailable if _Apply txt2img HRfix_ is not enabled.

- The _HRfix Autoscale Lock Px._ slider will try to set the most precise upscaling factor for your image, enforced between 1.0 and 4.0, while respecting the specified pixel size in the slider. Disable by setting to 0. Range between 0-1024, steps every 256, but will accept any manually entered integer. This option is unavailable if _Apply txt2img HRfix_ is not enabled.

  - Example: with _Lie to HRfix_ enabled, _HRfix Autoscale Lock Px._ set to 512, and reticle size of 1472x640

    - 1472 / 512 = 2.875
    - 640 / 512 = 1.25
    - 2.875 > 1.25
    - HRfix Scale automatically set to 2.9 (slider value rounds)
    - 1472 / 2.875 = 512
    - 640 / 2.875 = 222.609
    - openOutpaint sets requested firstpass resolution to 512x222 (math.floor)

    We genuinely, strongly recommend lying to HRfix. It won't mind.

- The _HRfix Steps_ slider allows you to set a different number of steps for the second pass.  If set to zero, uses the number of steps specified in the regular _Steps_ slider. This option is unavailable if _Apply txt2img HRfix_ is not enabled.

- The _Choose HRfix Upscaler_ allows you to select your desired upscaler to use with HRfix. This option is unavailable if _Apply txt2img HRfix_ is not enabled. 
  - NOTE: as of 2023-01-03, the Latent upscalers [crash when used with an inpainting model](https://github.com/AUTOMATIC1111/stable-diffusion-webui/issues/6281)

- The _HR Denoising_ slider allows you to set the denoising strength applied to the HRfix upscaler. This option is unavailable if _Apply txt2img HRfix_ is not enabled.

---

- The _Restore Faces_ option applies face restoration based on the parameters set in A1111 webUI if enabled.

- The _Sync cursor size_ option enforces parity between the Resolution slider in the Stable Diffusion settings and the Cursor Size sliders on the Dream and Img2Img tools when enabled. If disabled, the mouse scrollwheel will only affect the cursor size; Stable Diffusion's render settings become decoupled, allowing you to request a higher-resolution render in a small region as a sort of "alternative full-res inpainting" for example. If you've got incongruent reticle and render resolutions, the resolution indicators inside the reticle will display a smaller value for the mismatched render resolution, and color the reticle resolution green (if smaller than render resolution, resulting in a sharper output) or red (if larger, resulting in blurrier output) as shown [above](#reticle). See [here](https://github.com/zero01101/openOutpaint/pull/64#issuecomment-1336159914) for further information and demonstration of decoupled resoultion and reticle size. Defaults to `enabled`

- The _Resolution_ slider controls the size of the Stable Diffusion resolution. Defaults to `512` and affects both width and height.

- The _Steps_ slider controls the sampling steps for the dream request. Defaults to `30`

- The _CFG Scale_ slider adjusts the classifier-free guidance value for the dream request. Defaults to `7`

- The _Batch Size_ slider adjusts how many images are dreamed in a single batch and is strongly dependent on your available VRAM. Defaults to `2`

- The _Iterations_ slider adjusts how many batches are performed sequentially. Defaults to `2`

- The _Mask blur_ input sets the `mask_blur` value for any img2img API requests. Defaults to `0`

### Extensions 

![](./images/manual/extensionssettings.png)

- The _Dynamic Prompts_ checkbox simply enables/disables the [Dynamic Prompts extension](https://github.com/adieyal/sd-dynamic-prompts) if enabled, allowing for its syntax in prompt fields.
- The _ControlNet In/Outpainting_ checkbox enables a few options for using [ControlNet](https://github.com/Mikubill/sd-webui-controlnet) inpaint models:
  - _Inpaint Preprocessor_: Allows you to select which of the preprocessors to use - only displays those with _inpaint_ in the title
  - _Model_: Allows you to select which installed model to use - only displays those with _inpaint_ in the title
  - _Inpaint Mode_: Allows you to select which control mode to use - `balanced`, `+prompt` ("My prompt is more important"), and `+cn` ("ControlNet is more important")
  - _Resize Mode_: Allows you to select which resize mode to use - `resize` ("Just Resize"), `+crop` ("Crop and Resize"), and `+fill` ("Resize and Fill")
- If you have >=2 ControlNet units enabled in your A1111 webUI settings, enabling the _Reference as 1st CN Unit_ checkbox will move the inpainting module to unit 2 and enable "Reference Only" as model 1, and exposes the following options:  
    - _Reference Preprocessor_: Allows you to select which of the preprocessors to use - only displays those with _reference_ in the title
    - _Reference Fidelity_: Allows you to set your preferred style fidelity ratio - only applies in "balanced" reference mode
    - _Reference Mode_: Allows you to select which control mode to use - `balanced`, `+prompt` ("My prompt is more important"), and `+cn` ("ControlNet is more important")

ControlNet In/Outpainting is _enormously powerful_ and allows you to not only use non-inpainting models with openOutpaint easily, but also supports promptless in/outpainting.  
Example videos using non-inpainting checkpoints and promptless operation:
 - [Outpainting](https://github.com/zero01101/openOutpaint/assets/1649724/4fbbc27f-9e34-46a8-8f6d-b0718587c9cd)
 - [Inpainting](https://github.com/zero01101/openOutpaint/assets/1649724/b90a8e08-38bd-48aa-8f08-7313708781aa)

Please see ([a](https://github.com/Mikubill/sd-webui-controlnet/discussions/1464), [b](https://github.com/Mikubill/sd-webui-controlnet/discussions/1143), [c](https://github.com/Mikubill/sd-webui-controlnet/discussions/1597)) for further details regarding ControlNet operation.  

The _Reference as 1st CN Unit_ is kind of weirdly not useful, as generally an unrelated image would be supplied to the reference preprocessors to try and drive output to look more similar to what was provided, and in openOutpaint it simply sends the contents under the reticle as that reference image, which i _guess_ might be handy if your img2img denoise is really high and you want to at least keep the same color scheme?  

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

- The _Toggle Debug_ button may not be visible by default depending on the branch you're using or state of the project. This button shows some centering targets and exports image and mask pairs for debug purposes.

- The version number and link simply take you to the [openOutpaint Github repo](https://github.com/zero01101/openOutpaint).

- The _User Manual_ link takes you to this document.

### Context Menu

The contents of this section change dependent on the tool being used. Each tool will have a context menu detail section relevant to its use.

Common toggle buttons found in context menus:

|          | Snap to Grid | Invert Mask | Preserve Brushed Masks | Keep Unmasked | Remove ("carve") Background/Identical Pixels | 
| -------- | ----------------------------------------- | -------------------------------------------| ----------------------------------------------------- | --------------------------------------------- | --- |
| enabled  | ![](./images/manual/gridsnapenabled.png)  | ![](./images/manual/invertmaskenabled.png)  | ![](./images/manual/preservebrushedmasksenabled.png)  | ![](./images/manual/keepunmaskedenabled.png)  | ![](./images/manual/bgcarveenabled.png) |
| disabled | ![](./images/manual/gridsnapdisabled.png) | ![](./images/manual/invertmaskdisabled.png) | ![](./images/manual/preservebrushedmasksdisabled.png) | ![](./images/manual/keepunmaskeddisabled.png) | ![](./images/manual/bgcarvedisabled.png) | 

You can also hover your mouse over the buttons for a tooltip.

## History Palette

![](./images/manual/historypalette.png)

This is a simple but functional history log. You can freely undo previous options and redo them with the buttons at the bottom of the palette window, the keyboard shortcuts, or simply clicking on a specific history entry in the log. The _Scroll_ icon in the title bar will download a log of your session activity.

Note in the example image, step 6 is currently highlighted. Steps 7 and 8 are now considered in a "future" state, and any modifications to history at this point will negate their existence. For example, if a dream was placed and accepted on the canvas at this state, the history palette would change to the following and the two future-state "color brush draw" events are lost forever:  
![](./images/manual/modifiedhistory.png)

## Layers Palette

![](./images/manual/layerspalette.png)

Dream canvas layers can be managed here. Layer use is optional but _strongly recommended_ particularly for color sketch work.

The top-right icon on the title bar will reset the canvas zoom to 1x in the event you've zoomed in or out.  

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

## Script

![](./images/manual/emptyscript.png)

The _Script_ functionality is currently a bit experimental and minimally functional, and thus is somewhat "hidden" behind a hotkey ([`~`]).  There are a few built-in scripts (Loopback, Prompt Matrix, and X/Y/Z Plot) and a slot for a user-defined custom script which will be saved to localstorage.
 - The _Script Name_ field must contain the name as it is displayed within A1111 webUI. 
 - The _Script Args_ field content must be encapsulated in square brackets and formatted properly, and defaults to empty square brackets if no localstorage value is found.
    - Integers/Floats must be passed bare, but floats must contain a leading zero if the value is less than 1.  (e.g. _3.756_ or _0.2_, but not _.2_)
    - Bools must be passed bare and in lowercase (i.e. _true_ or _false_)
    - Strings/Enums must be encapsulated in double-quotes (e.g. _"value"_)
    - Int/Float ranges must be encapsulated in double quotes (e.g. _"0.1-2.5"_, _"2-12 [6]"_)

Built-in scripts can have the arguments list hovered over to display hints about the parameter order and accepted values, as well as default values applied.  
  - Built-in scripts cannot have their name changed, and they do _not_ save user changes to default values to localstorage; however, your settings should persist for the duration of your current session.

![](./images/manual/scripttooltip.png)

Using a custom script generally requires you to inspect the script's _.py_ file to understand the parameters it expects.  Let's look at _prompt\_matrix.py_ as an example to see how it's set up.
  - First, take note of the `title` definition  
  ![](./images/manual/promptmatrixtitle.png)  
  - Enter it as shown into the _Script Name_ field  
  ![](./images/manual/promptmatrixname.png)
  - Next, take note of the `run` definiton paying attention to the values and the order in which they're expected after the _self_ and _p_ arguments, as well as the `ui` definition to determine the type of paramter values expected.  
  ![](./images/manual/promptmatrixpyargs.png)
    - The first two values, _put\_at\_start_ and _different\_seeds_, are _Checkboxes_ in webUI which translates into a bool for API purposes.
    - The next two values, _prompt\_type_ and _variations\_delimiter_ are string enums which only accept the values as shown in the `gr.Radio(["value1", "valueX"])` arguments.
    - The last value, _margin\_size_, is an int which accepts any value between the listed minimum and maximum values.
  - Armed with this knowledge, fill in the _Script Args_ field with your desired values for the parameters.  
  ![](./images/manual/promptmatrixoowrongargs.png)
  - Uh oh.  
  ![](./images/manual/promptmatrixerror.png)
  - Seems we've made a mistake.  Let's inspect the A1111 webUI console.  
  ![](./images/manual/promptmatrixerrorconsole.png)
  - "Dash" isn't an accepted parameter for the "_variations\_delimiter_".  Correct that to either of the listed values in the arguments defined in the script's Python source.  
  ![](./images/manual/promptmatrixooargs.png)
  - That's better... i think?  
  ![](./images/manual/promptmatrixsuccess.png)
  - You can of course then scroll through the resultant individual images as desired like usual.

  Scripts are, as mentioned, still a work-in-progress and may not be perfectly stable or function as expected like they do in webUI natively.  Please feel free to [open a new issue](https://github.com/zero01101/openOutpaint/issues/new?assignees=zero01101%2C+seijihariki&labels=bug&template=bug_report.yml&title=%5BBug%5D%3A+) for any problems discovered.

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

_Please see the general [context menu section](#context-menu) for common context icon information._

- _Cursor Size_: adjusts the openOutpaint reticle size (and Stable Diffusion resolution _if Sync cursor size_ is enabled).
- _Snap to Grid_: enables or disables grid snapping for reticle placement
- _Invert Mask_: enables or disables A1111 mask inversion - _red_ masks have their contents mutated, while _blue_ masks have their contents preserved. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#masking-mode) for further details.
- _Preserve Brushed Masks_: if enabled, prevents masks drawn on the image from being automatically removed after the dream is generated.
- _Keep Unmasked_: mainly useful for unsynced resolution/cursor size scenarios with cursor sizes much larger than the render resolution, to increase inference knowledge of surrounding area - however, this brought the side effect of lowering the resolution of the entire targeted region, as Stable Diffusion was, in essence, working with an image downscaled to the resolution slider value, regardless of the cursor size. This option employs replacement of unmasked pixels with the original resolution content after dream completion. See [here](https://github.com/zero01101/openOutpaint/issues/99) for more context and information.
- _Remove Identical/BG Pixels_: if enabled, attempts to remove pixels in generated dreams that are identical (or as close as determined by parameters) from the existing content within the reticle.  This is somewhat janky and experimental.  
![](./images/manual/bgcarvedream.gif)  
- _Keep Unmasked Blur_: sets the pixel width of a Gaussian blur over the border of mask brushed inpaint regions and surrounding unmasked dream. Only available if "Keep Unmasked" is enabled.
- _BG Remove Blur_: sets the pixel width of a Gaussian blur over the "background" image content. Only available if "Remove Identical/BG Pixels" is enabled.
- _BG Remove Threshold_: sets the minimul RGB channel value delta to remove "identical" pixels from generated dreams. Only available if "Remove Identical/BG Pixels" is enabled.
- _Outpaint Type_: allows you to set the img2img type applied to outpainting, separately from the type applied to inpainting. "Original" is strongly suggested to be avoided for outpainting. Example using default openOutpaint prompts, DDIM, 30 steps, seed 2346, runwayML inpainting 1.5, CFG 7, outpainting vertically for 192px:
  | initial image | fill | original | latent noise | latent nothing |
  | --- | --- | --- | --- | --- |
  | ![](./images/manual/outpainttestfish.png) | ![](./images/manual/outpaintfill.png) | ![](./images/manual/outpaintoriginal.png) | ![](./images/manual/outpaintlatentnoise.png) | ![](./images/manual/outpaintlatentnothing.png) |
- _Overmask Px_: Possibly better described as "edge feathering", programmatically adds x pixels of semi-random mask blotching over image boundary edges to attempt to increase coherence and camouflage seams - please see [this discussion](https://github.com/zero01101/openOutpaint/discussions/27) for further information.
- _Generate-ahead count_: contiunually generates dreams (quantity limited by the slider value) after the initial generation batch so you can conveniently browse a constant firehose of output. See [here](https://github.com/zero01101/openOutpaint/discussions/139) and [here](https://github.com/zero01101/openOutpaint/pull/140) for context and discussion.

### Img2Img

![](./images/manual/img2imgtool.png)

This tool allows for img2img functionality against existing dreams.

By default, the _invert mask_ option is enabled the first time you select this tool. With this option enabled, you can use the img2img tool without having applied any mask to the image being modified and simply click on top of existing dreams to mutate them. If this option is disabled, img2img will only apply against masked content.

Note that including "empty" (transparent) space within an img2img reticle target will result in flat black. Generally, the Img2Img tool is **not** recommended for outpainting use.

This tool will generate white marching ants while an operation is in progress.

Just like the Dream tool, you can queue as many instances as you'd like, and draw arbitrary reticle rectangle regions.

_[PROTIP](https://doomwiki.org/wiki/Protip_meme): try leaving your prompt completely empty, enable "Invert Mask", and use img2img over an existing dream section to get "variations" of the existing content_

**Img2Img Context Menu**

![](./images/manual/img2imgcontext.png)

_Please see the general [context menu section](#context-menu) for common context icon information._

- _Cursor Size_: adjusts the openOutpaint reticle size
- _Snap to Grid_: enables or disables grid snapping for reticle placement
- _Invert Mask_: enables or disables A1111 mask inversion - _red_ masks have their contents mutated, while _blue_ masks have their contents preserved. See [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#masking-mode) for further details. Defaults to `enabled` upon first launch of the tool to allow use without manual masking.
  - **_If you are using img2img over a color brush sketch with "affect mask" enabled, disable this option._**
- _Preserve Brushed Masks_: if enabled, prevents masks drawn on the image from being automatically removed after the dream is generated.
- _Keep Unmasked_: mainly useful for unsynced resolution/cursor size scenarios with cursor sizes much larger than the render resolution, to increase inference knowledge of surrounding area - however, this brought the side effect of lowering the resolution of the entire targeted region, as Stable Diffusion was, in essence, working with an image downscaled to the resolution slider value, regardless of the cursor size. This option employs replacement of unmasked pixels with the original resolution content after dream completion. See [here](https://github.com/zero01101/openOutpaint/issues/99) for more context and information.
- _Remove Identical/BG Pixels_: if enabled, attempts to remove pixels in generated dreams that are identical (or as close as determined by parameters) from the existing content within the reticle.  This is ~~somewhat~~ janky and experimental.  
![](./images/manual/bgcarvei2i.gif)  
- _Keep Unmasked Blur_: sets the pixel width of a Gaussian blur over the border of mask brushed inpaint regions and surrounding unmasked dream. Only available if "Keep Unmasked" is enabled.
- _BG Remove Blur_: sets the pixel width of a Gaussian blur over the "background" image content. Only available if "Remove Identical/BG Pixels" is enabled.
- _BG Remove Threshold_: sets the minimul RGB channel value delta to remove "identical" pixels from generated dreams. Only available if "Remove Identical/BG Pixels" is enabled.
- _Inpaint Type_: allows you to set the img2img type applied to inpainting. "Original" is suggested for inpainting. Example using default openOutpaint prompts, DDIM, 30 steps, seed 9865, runwayML inpainting 1.5, CFG 7, denoising .7, border mask gradient enabled, keep border size 64:
  | initial image and mask | fill | original | latent noise | latent nothing |
  | --- | --- | --- | --- | --- |
  | ![](./images/manual/inpainttestfish.png) | ![](./images/manual/inpaintfill.png) | ![](./images/manual/inpaintoriginal.png) | ![](./images/manual/inpaintlatentnoise.png) | ![](./images/manual/inpaintlatentnothing.png) |
- _Denoising Strength_: sets the A1111 img2img denoising strength value
- _iP2P Image CFG Scale_: if you have the Instruct-Pix2Pix model loaded, this parameter sets the "Image CFG Scale" value in webUI's img2img tab. If the Instruct-Pix2Pix model is not being used, this slider should not have any affect whatsoever.
- _Inpaint Full Resolution_: enables or disables A1111 ~~full resolution~~ "only masked area" inpainting - see [here](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features#inpaint-area) for further details.  The reticle size and render resolution must match if this is enabled.
  | enabled | disabled |
  | --- | --- |
  | ![](./images/manual/inpaintfullresolutionenabled.png) | ![](./images/manual/inpaintfullresolutiondisabled.png)
- _Border Mask Gradient_: applies a soft gradient to the border mask if applied
  | enabled | disabled |
  | --- | --- |
  | ![](./images/manual/bordermaskgradientenabled.png) | ![](./images/manual/bordermaskgradientdisabled.png)
- _Keep Border Size_: if set greater than 0, this prevents the content of the image _X_ pixels away from the image edge from being modified.
- _Generate-ahead count_: contiunually generates dreams (quantity limited by the slider value) after the initial generation batch so you can conveniently browse a constant firehose of output. See [here](https://github.com/zero01101/openOutpaint/discussions/139) and [here](https://github.com/zero01101/openOutpaint/pull/140) for context and discussion.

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
- _Clear_ button: clears all painted mask brushstrokes (keyboard shortcut [`DEL`])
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
  | enabled | disabled |
  | --- | --- |
  | ![](./images/manual/affectmaskenabled.png) | ![](./images/manual/affectmaskdisabled.png)
- _Brush Size_: adjusts the size of the brush blob, can also be controlled using mousewheel scrolling
- _Brush Opacity_: adjusts the opacity of the painted brushstrokes, which can affect resultant output
- _Brush Blur_: adjusts the edge blurring of the painted brushstrokes, which can affect resultant output
- _Untitled Big Color Button_: allows you to select a new color to paint with
- _Eyedropper_: allows you to select a color from the existing canvas

### Marquee Select

![](./images/manual/selecttool.png)

This tool allows you to select an arbitrary portion of the output canvas. The selection can be moved, scaled, saved, or deleted as desired.

You can rotate (circular handle, center of top edge) or scale (square handles, image corners) selections by clicking and dragging the appropriate handles. Hold shift to snap on 45-degree angles while rotating.

![](./images/manual/rotateandscalehandles.png)

- Move the selection by simply dragging within the selected region
- Scale the selection by dragging one of the corner boxes
- Delete the selection with the [`DEL`] key
- Respects and interacts with layer selections  
  ![](./images/manual/layerselect.gif)

This tool does not use the common reticle cursor, but instead uses a crosshair.

**Marquee Select Context Menu**

![](./images/manual/selectcontext.png)

- _Snap to Grid_: enables or disables grid snapping for crosshair placement and selection movement/scaling. Please see the general [context menu section](#context-menu) for common context icon information.
- _Keep Aspect Ratio_: if enabled, constrains any scaling of the selection to match the original selection's aspect ratio. If disabled, you can squash and stretch that thing however you'd like to.
  | enabled | disabled |
  | --- | --- |
  | ![](./images/manual/keepaspectratioenabled.png) | ![](./images/manual/keepaspectratiodisabled.png)
- _Mirror Selection_: if enabled, horizontally mirrors the selected image 
  | enabled | disabled |
  | --- | --- |
  | ![](./images/manual/horizmirrorenabled.png) | ![](./images/manual/horizmirrordisabled.png)
- _Use Clipboard_: will be disabled entirely if unsupported by your browser's privacy/security settings. Allows you to copy selected region to your system clipboard using [`CTRL`]+[`C`], or paste image data onto the canvas using [`CTRL`]+[`V`].
  | enabled | disabled |
  | --- | --- |
  | ![](./images/manual/useclipboardenabled.png) | ![](./images/manual/useclipboarddisabled.png)
- _Peek Opacity_: allows you to see an onion-skinned transparency of a selection made on a lower layer.
  ![](./images/manual/peek.gif)
- _Save Sel._ button: downloads the defined region of the selected layer as a .png to your computer
- _Resource_ button: adds the defined region of the selected layer as a stampable resource
- _Save Vis._ button: downloads the defined region of all visible layers as a .png to your computer
- _Vis. to Res._ button: adds the defined region of all visible layers as a stampable resource

For instance, given the following image content and layer structure with "sea 1" selected:
  ![](./images/manual/selvsvis01.png)

  | Save Sel/Resource                   | Save Vis./Vis. to Res.              |
  | ----------------------------------- | ----------------------------------- |
  | ![](./images/manual/selvsvis02.png) | ![](./images/manual/selvsvis03.png) |

- _Send To_ selector (extension only): allows you to send the selected image content directly back to an existing webUI tab (i.e. extras, img2img)


### Stamp

![](./images/manual/stamptool.png)

This tool allows you to stamp resources which can be imported from arbitrary images already on your computer, selections made by the Marquee Select tool, or individual dreams presented in a prior batch. You can simply drag an image file over the resource browser or use the _Upload Image_ button to add images from your computer.

A selected image can be unselected either by clicking it again in the resource browser, or simply right-clicking on the canvas.

You can rotate the resource before stamping by holding down left click and moving your mouse. Hold shift to snap on 45-degree angles.

![](./images/manual/rotatestamp.gif)

You can also scale the resource before stamping by using the scrollwheel (or equivalent touchpad gesture), or by using the _Scale_ slider.  Hold shift to fine-tune scaling.

![](./images/manual/scalestamp.gif)

Resources are preserved between sessions in browser [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) storage.

This tool does not use the common reticle cursor, but instead uses a crosshair and stamp preview.

**Stamp Context Menu**

![](./images/manual/stampcontext.png)

- _Snap to Grid_: enables or disables grid snapping for crosshair placement. Please see the general [context menu section](#context-menu) for common context icon information.
- _Flip Stamp_: flips the stamp along the vertical axis (keyboard shortcut [`-`])
  | enabled | disabled |
  | --- | --- | 
  | ![](./images/manual/flipdisabled.png) | ![](./images/manual/flipenabled.png) | 
- _Mirror Stamp_: mirrors the stamp along the horizontal axis (keyboard shortcut [`=`])
  | enabled | disabled |
  | --- | --- | 
  | ![](./images/manual/mirrordisabled.png) | ![](./images/manual/mirrorenabled.png) | 
- _Scale_ slider: adjusts the size of the stamped resource, from 0.01x to 10x. Affected by scrollwheel/gesture.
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
- _Snap to Grid_: enables or disables grid snapping for reticle placement. Please see the general [context menu section](#context-menu) for common context icon information.
