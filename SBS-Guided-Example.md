# First Run Step-by-Step Guided Example

## Preface

### Disclaimers

**EXACTNESS OF IMAGE IS NOT GUARANTEED, PARTICULARLY IF USING XFORMERS** and probably many other options but xformers is infamous for being somewhat nondeterministic

### Assumptions

This example makes a few assumptions that may not be the same as how your local environment is configured.  
The following assumptions are made:

- webUI will be hosted at http://127.0.0.1:7860
- openOutpaint will be hosted at http://127.0.0.1:3456

You can host openOutpaint and/or webUI on completely different machines, specify alternative ports, require HTTPS, etc - if you're doing so, simply use the value appropriate to your installation instead of the defaults listed above.

### Prerequisites

This example also has the following prerequisites:

- webUI at commit [44c46f0](https://github.com/AUTOMATIC1111/stable-diffusion-webui/commit/44c46f0ed395967cd3830dd481a2db759fda5b3b) or more recent
- model sd-v-1-5-inpainting.ckpt [3e16efc8](https://huggingface.co/runwayml/stable-diffusion-inpainting/tree/main) (and preferably the [SD1.5 VAE](https://huggingface.co/stabilityai/sd-vae-ft-mse/tree/main) _([VAE installation instructions](https://www.reddit.com/r/StableDiffusion/comments/yao8ps/what_is_everyones_default_model_now/itc7j5w/?context=3)_))
- SD webUI option `Eta noise seed delta` set to value `31337` - **note this is not a prerequisite of openOutpaint, but merely to get as-close-to-identical results to this example guide's output**

## Intro

This example will be a step-by-step walkthrough with specific models, seeds, prompts, and other values used to ensure identical results are able to be achieved. Please don't deviate from the values supplied for anything not listed in the above assumptions section to ensure you receive the same output and essentially make sure all's working as expected.

This example assumes that A1111 webUI is already installed and operational and that openOutpaint is _not_ installed or downloaded. Feel free to skip any steps related to downloading/extracting openOutpaint if you've already done so.

The intent of this guide is by no means whatsoever to produce anything even remotely confusable with Art so don't expect a masterpiece, best quality, masterpiece, 4k, trending on artstation, greg rutkowski. This is merely a quick introduction to how openOutpaint's feature set works and is not a [comprehensive usage manual](https://github.com/zero01101/openOutpaint/wiki/Manual).

Screenshots were taken using Firefox on Windows, so your browser may appear differently than some of the screenshots. This should not affect openOutpaint nor Stable Diffusion.

## Step-by-Step

- "Install" the openOutpaint repository either by simply downloading the current codebase as a .zip file, then extract the contents of that .zip file to a new folder, or via `git clone` if you're comfortable with using git directly.

![000 get zipfile](./images/usage/000%20get%20zipfile.png)

- In your webUI installation directory, open `webui-user.bat/sh` in a text editor, and ensure the line starting with `set COMMANDLINE_ARGS=` contains the following: `--api --cors-allow-origins=http://127.0.0.1:3456`, then save the file.

![001 webui user bat](./images/usage/001%20webui%20user%20bat.png)

- Run the newly-saved `webui-user` script file and wait for it to report that webUI is ready.  
  _(please note: http://0.0.0.0:7860 is a result of the `--listen` COMMANDLINE_ARGS flag which is only necessary if you wish to access webUI from another computer on your LAN. Your instance will likely report http://127.0.0.1:7860 instead if you do not have that flag enabled.)_

![002 webui running](./images/usage/002%20webui%20running.png)

- Once webUI is successfully running, open the directory where you have cloned/unzipped openOutpaint into and run `openOutpaint.bat/sh` to launch the tiny Python local webserver. It will state that it is serving HTTP on port 3456 as specified in the batch or shell script file.

![003 python server running](./images/usage/003%20python%20server%20running.png)

- Now that both applications are running, go to your web browser and navigate to http://127.0.0.1:3456. On the first launch, you will be prompted to confirm the webUI API address. This can of course be updated later if necessary.

![004 first time here](./images/usage/004%20first%20time%20here.png)

- After confirming the host address, a few quick checks are made to ensure maximum outpainting compatibility, and openOutpaint offers to update a few webUI settings to the recommended values automatically if non-optimal values are detected. The changes are:

  - option `Inpainting conditioning mask strength`, sets value to 1.0
  - option `Apply color correction to img2img results to match original colors.`, sets value to false/disabled

![005 recommended settings](./images/usage/005%20recommended%20settings.png)

- Welcome to openOutpaint! We'll be leaving the default prompts and canvas size alone, so let's start with the **Stable Diffusion settings** button. Click that to expand the available options, and set the following:

  - Model: SD v1.5 Inpainting _(titled `runwayML-sd-v1-5-inpainting` in screenshots)_
  - Sampler: DDIM
  - Seed: 2346
  - Auto txt2img HRfix: disabled
  - Resolution: 512
  - Steps: 30
  - CFG Scale: 7
  - Batch Size: (select a quantity appropriate for your available VRAM, max of 8)
  - Iterations: 1

![006 sd settings](./images/usage/006%20sd%20settings.png)

- Once you've got those set, you can click the **Stable Diffusion settings** button again to minimize those options if desired. Move the mouse cursor somewhere over the checkerboard background and click to start the txt2img process which we will lovingly call "𝒹𝓇𝑒𝒶𝓂𝒾𝓃𝑔". You'll be presented with a progress estimations at the top of the dream region, and an **Interrupt** button to rudely halt the dreaming. When the final image appears, a new set of buttons will be presented beneath the dream - click "Y" or press your [`↩`] key to accept the first image for now.

![007 finished dream](./images/usage/007%20finished%20dream.png)

- Time to outpaint! Leaving _Snap to Grid_ enabled, click to the southwest of the original image, expanding the lower portion by 2 rows, and the left edge by 3 columns.

![008 lets outpaint](./images/usage/008%20lets%20outpaint.png)

- Whoops, there's a pretty rough seam there, quite unpleasant. Let's click the "N" button or press your [`ESC`] key to cancel that batch.

![009 bad seam](./images/usage/009%20bad%20seam.png)

- At the bottom of the main openOutpaint options panel, drag the _Overmask px_ slider to 20 pixels, and outpaint over the same area of image once more. Much better. Click through the rendered images if your batch size is greater than 1 (you can also request an additional batch by clicking the "+" button or pressing the [`+`] key on your keyboard but it's useless with a fixed seed), however for the purposes of this example, select the first image to continue. You can quickly jump back to the original image (or empty space) in your current accept/reject batch by clicking the "X of Y" button between the < and > buttons as well.

![010 better seam](./images/usage/010%20better%20seam.png)

- Let's give these fish more room to explore. Expand the left edge by 4 columns, keeping the bottom edge aligned with the new lower boundary. Unless otherwise noted, from here on out it'll be assumed that the first image in a batch will be used for the rest of this example guide.

![011 more room](./images/usage/011%20more%20room.png)

- Now let's give them some vertical space too. Use your mouse scrollwheel or the _Cursor Size_ slider to double the size of the reticle all the way up to 1024 px. Leave the existing dream collage at the southwest corner of the new boundary box.

![012 big more room](./images/usage/012%20big%20more%20room.png)

- Hmm, kind of blurry isn't it? openOutpaint's cursor size isn't tied to the requested render size, meaning you can request a large dream in a small target area, or vice versa, or use it as "intended" and match them - all up to you. Click "N" to cancel the quarter-resolution dream. Click the **Stable Diffusion settings** panel button if you closed it previously, and ensure the following options are set as follows:

  - Auto txt2img HRfix: enabled
  - Resolution: 1024
  - Batch Size: (you may need to reduce this value in the event that your VRAM can't handle the quadrupled resolution demands, and you'll receive an error about it if that happens)

![012b whoops](./images/usage/012b%20whoops.png)

![012c error handling](./images/usage/012c%20error%20handling.png)

Now click in the same area as the previous step to give our fish some vertical room, but in the correct resolution this time.

![013 thats better i think](./images/usage/013%20thats%20better%20i%20think.png)

- Certainly better coherence and visual clarity, but the sad guy in the middle is a little depressing. Let's fix him. Click the **Mask Brush** tool (keyboard shortcut: [`M`]) in the floating toolbar on the right-hand side of the screen, and let's paint out the sad like it never existed. You can click the "Preview" button in the Context Menu on the left-hand main options to see the mask without transparency if desired.

![014a sad mask 1](./images/usage/014a%20sad%20mask%201.png)

![014b sad mask 2](./images/usage/014b%20sad%20mask%202.png)

- Now that we've masked away the sad, select the dream tool (keyboard shortcut: [`D`]), scroll your mousewheel down to a cursor size of 512 and set the Stable Diffusion settings resolution to match, and make sure the txt2img HRfix option is disabled. Since the region is masked, you don't need to be precise about where you click on the canvas as long as the entire masked region is within the boundary reticle. _**NOTE: Resultant output images will certainly differ just due to human-drawn mask differences. Determinism is no longer applicable as human variables and behavior cannot be accurately quantified with current models.**_

![015 masked image result](./images/usage/015%20masked%20image%20result.png)

- Hmm, that's really not a lot better. Cancel that by clicking "N", then choose the mask brush tool again and click the "Clear" button at the bottom of the Context Menu, or you can also "paint" with a right-click over the masked region to erase it. After you've erased the mask, select the img2img tool (keyboard shortcut: [`I`]), crank its _Denoising Strength_ option to `0.95` and click over that sad fish walrus thing.

![016 img2img fish](./images/usage/016%20img2img%20fish.png)

- Well alright, seems our sad creature has simply been absorbed into the coral, but that's probably for the best anyway.

![016b where did the sad fish go :( ](./images/usage/016b%20where%20did%20the%20sad%20fish%20go.png)

- Let's do something with that other fish at the northwest corner. Click the **Prompts** button and change the primary prompt to `an octopus`, then click the img2img tool over the fish, aligning with the northwest corner of the dream collage.

![017 pre octopus](./images/usage/017%20pre%20octopus.png)

- Now we have an octopus.

![018 now we have an octopus](./images/usage/018%20now%20we%20have%20an%20octopus.png)

- Just out of curiosity, let's click the interrogate tool (keyboard shortcut: [`N`]) and click directly over the octopus

![019 interrogate tool](./images/usage/019%20interrogate%20tool.png)

- Now I can't say I understand how deterministic CLIP is for given visual inputs and I'm pretty sure I've set some various options I've forgotten about so you may have different results, but I was informed that the octopus looks like the following:

![020 interrogate results](./images/usage/020%20interrogate%20results.png)

- As long as you received some kind of result, simply click OK to replace your prompt just for fun. Select the img2img tool again and click the northeast corner of your dream collage. Click the Y button immediately without a second's thought when it completes.

![021 interrogate dream](./images/usage/021%20interrogate%20dream.png)

- I, uh... I got this.

![022 ok then](./images/usage/022%20ok%20then.png)

- Maybe I shouldn't have been so cavalier suggesting we click Y without a second's thought. Press [`CTRL`]+[`Z`] or click the "undo" button in the floating _History_ palette to remove... whatever it is we just made. The history palette should reflect the changes we just made by highlighting the previous action. You can click around in here freely if you'd like, but return to the penultimate action once you're done.

![023 history palette](./images/usage/023%20history%20palette.png)

- Let's try to forget the tragedy of the sad fish walrus thing. Click the "Add Layer" button in the floating **Layers Palette**, likely in the bottom-right of your window. Select the color brush tool (keyboard shortcut: [`C`]) and draw a barrel in the southeast corner of the dream collage. Let out your inner art major. Change paint colors with the large button on the bottom of the Context Menu, or use the eyedropper tool to select a color already on the canvas.

![024 barrel](./images/usage/024%20barrel.png)

- Change your prompt to `a barrel`, select the img2img tool, **disable the _Invert Mask_ option**, and click over the "barrel". _**NOTE: Resultant output images will guaranteed differ from this point forward unless you drew PRECISELY the same barrel as I did.**_

![025 img2img barrel options](./images/usage/025%20img2img%20barrel%20options.png)

![026 output barrel](./images/usage/026%20output%20barrel.png)

- Click the _Select Image_ tool (keyboard shortcut: [`S`]) and draw a box around your shiny new barrel. Click the "Resource" button at the bottom of the Context Menu, and start randomly left-clicking to stamp your new resource. You can right-click to deactivate the stamp resource when you're done playing around, then [`CTRL`]+[`Z`] your way back out of that mess, or just click on the "Image Dream" history entry prior to the "Image Stamp" entries.

![027 too many barrels](./images/usage/027%20too%20many%20barrels.png)

You can also scale stamped resources or selections using the handles arbitrarily.

![028 random scaling](./images/usage/028%20random%20scaling.png)

At this point, you should have a decent understanding of the basic functionality of openOutpaint and how to use its main features - have fun and play around with all the options and tools! You can always reset back to factory state using the "Reset to defaults" button in the **Debug Info** menu if something goes particularly out of control.
