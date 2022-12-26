### Color Brush

![](../../images/manual/colorbrushtool.png)

This tool allows you to sketch new images, practically exclusively for later use with the img2img tool.

This tool does not use the common reticle cursor, but instead uses a "blob".

It is _strongly recommended_ to use this tool on new layers, as right-click erasing will affect any dreamed images - the sketch and dream exist within the same [canvas context](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D).

Please note that while color brush actions are "historical" and can be undone, if the "Affect Mask" option is enabled the resultant masks will _not_ be undone. Manually erasing a color brush sketch _will_ however also erase the generated mask.

**Color Brush Context Menu**

![](../../images/manual/colorbrushcontext.png)

- _Affect Mask_: this option enables or disables the automatic generation of brushed mask to match the sketch. Unless you're legitimately an mspaint deity, you'll almost certainly want to leave this option turned on.
- _Brush Size_: adjusts the size of the brush blob, can also be controlled using mousewheel scrolling
- _Brush Opacity_: adjusts the opacity of the painted brushstrokes, which can affect resultant output
- _Brush Blur_: adjusts the edge blurring of the painted brushstrokes, which can affect resultant output
- _Untitled Big Color Button_: allows you to select a new color to paint with
- _Eyedropper_: allows you to select a color from the existing canvas
