## Requirements

As we rely on AUTOMATIC1111 webUI for all Stable Diffusion operations, openOutpaint carries largely identical requirements to A1111 webUI. An RTX-series GPU is strongly recommended. You will also need an Stable Diffusion model specifically aware of inpainting. [RunwayML's 1.5 inpainting model](https://huggingface.co/runwayml/stable-diffusion-inpainting) and [StabilityAI's 2.0 inpainting model](https://huggingface.co/stabilityai/stable-diffusion-2-inpainting/tree/main) are _strongly_ recommended.

### webUI Launch Script / COMMANDLINE_ARGS

openOutpaint relies on the API exposed optionally by AUTOMATIC1111 webUI. To enable the API, you'll need to modify your `webui-user.bat` or `webui-user.sh` file in your A1111 webUI installation directory. Open the script appropriate to your operating system in any text editor, and locate the line containing COMMANDLINE_ARGS. If the script has commented the line out using a # character at the beginning of the line, remove that character to uncomment the line (e.g. `webui-user.sh`). Add the `--api` and `--cors-allow-origins=http://127.0.0.1:3456` flags (replacing the address in cors-allow-origins to match any difference on your local environment, such as a changed port or entirely different IP address if using A1111/openOutpaint over a LAN.)

Example modifications:

| webui-user.sh                         | webui-user.bat                         |
| ------------------------------------- | -------------------------------------- |
| ![](../images/manual/webuiusersh.png) | ![](../images/manual/webuiuserbat.png) |

The flag `--gradio-debug` disables the API routes necessary for image generation and using it is incompatible with openOutpaint. Please remove it from your COMMANDLINE_ARGS before using openOutpaint, if applicable.

### openOutpaint Launch Script

openOutpaint comes with a very simple launch script for Windows (`openOutpaint.bat`) and Linux/Mac (`openOutpaint.sh`). Once A1111's webUI has been launched and is available in your browser, you can run the appropriate openOutpaint launch script to spin up a minimal Python webserver, hosting openOutpaint on your localhost address on port 3456. You can alter the openOutpaint launch script to change the port if desired.

The Windows launch script explicitly binds openOutpaint to address 0.0.0.0 to avoid inadvertantly binding to an IPv6 address.

### Direct A1111 webUI Extension

[openOutpaint is now available as a native A1111 extension](https://github.com/zero01101/openOutpaint-webUI-extension) directly from within webUI. Simply open the "Extensions" tab, open the "Available" subtab, and click the "Load From" button with the default index URL value. openOutpaint should appear in the list of available extensions you can install directly into webUI. Doing so will allow you to remove the `--cors-allow-origins` flag from your webui-user launch script, but does still require the `--api` flag to be set.
