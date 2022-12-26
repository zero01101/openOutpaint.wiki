### Marquee Select

![](../../images/manual/selecttool.png)

This tool allows you to select an arbitrary portion of the output canvas. The selection can be moved, scaled, saved, or deleted as desired.

- Move the selection by simply dragging within the selected region
- Scale the selection by dragging one of the corner boxes
- Delete the selection with the [`DEL`] key
- Respects and interacts with layer selections
  ![](../../images/manual/layerselect.gif)

This tool does not use the common reticle cursor, but instead uses a crosshair.

**Marquee Select Context Menu**

![](../../images/manual/selectcontext.png)

- _Snap to Grid_: enables or disables grid snapping for crosshair placement and selection movement/scaling
- _Keep Aspect Ratio_: if enabled, constrains any scaling of the selection to match the original selection's aspect ratio. If disabled, you can squash and stretch that thing however you'd like to.
- _Use Clipboard_: will be disabled entirely if unsupported by your browser's privacy/security settings. Allows you to copy selected region to your system clipboard using [`CTRL`]+[`C`], or paste image data onto the canvas using [`CTRL`]+[`V`].
- _Peek Opacity_: allows you to see an onion-skinned transparency of a selection made on a lower layer.
  ![](../../images/manual/peek.gif)
- _Save Sel._ button: downloads the defined region of the selected layer as a .png to your computer
- _Resource_ button: adds the defined region of the selected layer as a stampable resource
- _Save Vis._ button: downloads the defined region of all visible layers as a .png to your computer
- _Vis. to Res._ button: adds the defined region of all visible layers as a stampable resource

For instance, given the following image content and layer structure with "sea 1" selected:
![](../../images/manual/selvsvis01.png)

| Save Sel/Resource                       | Save Vis./Vis. to Res.                  |
| --------------------------------------- | --------------------------------------- |
| ![](../../images/manual/selvsvis02.png) | ![](../../images/manual/selvsvis03.png) |
