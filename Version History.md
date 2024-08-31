## version history

| version | description |
| --- | --- |
| 0.0.1 | txt2img proof of concept |
| 0.0.2 | img2img outpainting proof of concept |
| 0.0.3 | image masking/img2img inpainting proof of concept |
| [0.0.4](https://github.com/zero01101/openOutpaint/commit/01f8c6ab3f49739439a0990d6f5f0967a9a0bf12) | batch size/batch count, approve/reject system implementations, snap-to-grid, other people are now allowed to see this thing |
| [0.0.4.1](https://github.com/zero01101/openOutpaint/commit/02cb01ac062ef93878ff4161eabcedfa8e125be6) | extremely minor revisions |
| [0.0.4.2](https://github.com/zero01101/openOutpaint/commit/70ad4fe081bdbd507afc5af3cc2a4435924b66e3) | pull requests (&lt;3), downloaded images now have a timestamped name, css breakout because hopefully this will become halfway attractive enough to benefit from non-inline stylesheets |
| [0.0.4.3](https://github.com/zero01101/openOutpaint/commit/fca2e01b8a4ecfe3d062c4090d5886e1033e8f38) | overmasking, settings saved to localstorage |
| [0.0.5](https://github.com/zero01101/openOutpaint/commit/3b7f4e3759d0d1f3b38eba7249e5b58bc8162c75) | import arbitrary image from user's machine, "auto" txt2img hires fix, Very Important "new image" button |
| [0.0.5.1](https://github.com/zero01101/openOutpaint/commit/54577d4f15fd7d014aaf2471e0042b3c48735e9c) | erase rendered imagery with right click, ensure webUI is running |
| [0.0.5.5](https://github.com/zero01101/openOutpaint/commit/dac188dbfb086d3063f14b1a6a6a5b3add1aa5f5) | highly attractive and functional floating control panel which will be extremely useful for infinite canvas |
| [0.0.5.6](https://github.com/zero01101/openOutpaint/commit/d9fb87acec6653f19a9dac7777bd866782303ebc) | _FINALLY_ the sliders update their values in realtime, a nice overall start on cleaning up my mess |
| [0.0.5.7](https://github.com/zero01101/openOutpaint/commit/a96fd116d750e38ce8982104ae5e5c966746fdc4) | the majestic return of mask erasing, removed unnecessary overmask toggle |
| [0.0.6](https://github.com/zero01101/openOutpaint/commit/25681b3a83bbd7a1d1b3e675f26f141692d77c79) | absolutely brilliant undo/redo system, logical and straightforward enough to the point where even i can understand what it's doing |
| [0.0.6.1](https://github.com/zero01101/openOutpaint/commit/8002772ee6aa4b2f5b544af82cb6d545cf81368f) | finally think i've got overmasking working better with a bit of "humanization" to the automated masks, please play around with it and see if it's any better or just sucks in general |
| [0.0.6.5](https://github.com/zero01101/openOutpaint/commit/74d5f13aa582695e3e359ad46f7e629a25fb0091) | checkerboard background, far more attractive painted masking, HUGE code cleanup omg |
| [0.0.6.9](https://github.com/zero01101/openOutpaint/commit/3b91a89214e22930ad75fdc2d9e6e79a5f40ee82) | upscaler support for final output image |
| [0.0.7](https://github.com/zero01101/openOutpaint/commit/9916ee891738a56cb827e67f9fbe0cffab27fc60) | floating toolbar, img2img tool, border masking, change model from UI, general _very needed_ code cleanup and modernization |
| [0.0.7.5](https://github.com/zero01101/openOutpaint/commit/bbdfef937d28f607b601013c75de0f9049739488) | giant arbitary image handling and marquee select tool update |
| [0.0.8](https://github.com/zero01101/openOutpaint/commit/9b174d66c9b9d83ce8657128c97f917b473b13a9) | inpaint color brush, stamp resource management, error handling, style selector, big ol' QOL shine |
| [0.0.8.1](https://github.com/zero01101/openOutpaint/commit/083f481e17e0d63baddae3a735412e622119b640) | interrogate tool |
| [0.0.9](https://github.com/zero01101/openOutpaint/commit/de05a1ecbac2e527ed9cf65c966542da0a8bed7a) | layer functionality and management, tool spitshine |
| [0.0.9.5](https://github.com/zero01101/openOutpaint/commit/9af58c7ee6640d835d1035069ad7779b6aab9d0f) | user-resizable canvas dimensions, custom select HTML element, image 0 of X included for img2img convenience |
| [0.0.9.6](https://github.com/zero01101/openOutpaint/commit/2499aa2bb0fe9872bd73415d05d397bc17dfd3a3) | checks for `--api` flag, bugfixes, windows launch script change to avoid IPv6 binding, fancy custom multiselect HTML element, intermediary resource downloading |
| [0.0.10](https://github.com/zero01101/openOutpaint/commit/b038059ffba09a48d7e766b501efd57b02af2257) | dream queueing, prompt history, optional cursor/dream resolution sync, non-square arbitrarily dragged dream regions, force-keep unmasked dream regions for incongruent reticle/rendor resolutions and optional blur-blending, mouse/wheel approve/reject/moar shortcuts, use seed button for random seeds |
| [0.0.11](https://github.com/zero01101/openOutpaint/commit/dd52529b6d74851be5be77cdedca1c5b8238bc7d) | an effectively infinite canvas 🔥 |
| [0.0.12](https://github.com/zero01101/openOutpaint/commit/29321a9467e05e33aad427cdecd8b8c1418259f4) | adds ability to use as a [direct webUI extension](https://github.com/zero01101/openOutpaint-webUI-extension), UX tweaks, layer system upgrades |
| [0.0.12.1](https://github.com/zero01101/openOutpaint/pull/118) | adds preserve brushed masks option |
| [0.0.12.2](https://github.com/zero01101/openOutpaint/commit/fbe1f613c6b9bd9caffdcfcfc73cc1c5762f3084) | handy inpainting-or-not model highlighting, img2img inpaint mode selector, [HRfix](https://github.com/zero01101/openOutpaint/issues/137#issuecomment-1368169409) [lock px](https://www.youtube.com/channel/UCm9K6rby98W8JigLoZOh6FQ) |
| [0.0.12.3](https://github.com/zero01101/openOutpaint/commit/0181091ceb3368a417e1dcc197a3ffab5896928c) | eager generation ([a](https://github.com/zero01101/openOutpaint/discussions/139), [b](https://github.com/zero01101/openOutpaint/pull/140/)), additional user settings |
| [0.0.12.5](https://github.com/zero01101/openOutpaint/commit/a3cfebff3f8ea270043440e0e5facaceb6ae7052) | ಠ_ಠ complete rework of HRfix functionality and fallback to outdated method if indicated by API, nifty new button checkboxes, firefox addon compatibility buff, ability to specify discrete inpaint/outpaint mask fill modes, better first run experience, inpainting model color indication, better alert/error notifications and page exit confirmation, single-image removal button, relaxes a bit with checking server status so much |
| [0.0.13](https://github.com/zero01101/openOutpaint/commit/87cc1d8fa94b0c34df92958f30ff85405432c9e3) | fancy-pants scroll-wheel scaling and drag rotation for stamped images, adds rotation to marquee selections, model refresh button, promptless expando-canvas ctrl shortcut |
| [0.0.13.1](https://github.com/zero01101/openOutpaint/commit/85776d86371cd8d07cf92661499da71dfa4ea53a) | miserable temporary upscaler hardcoded list grumble grumble |
| [0.0.13.2](https://github.com/zero01101/openOutpaint/commit/bd5581fdbf3a7dbe1637ece4684a0fb18129aacd) | removal of hacky upscalers API request entirely, endpoint now reliably returns correct upscalers <3 still falls back to hardcoded list in case of error response |
| [0.0.14](https://github.com/zero01101/openOutpaint/commit/c7a68f3e37eaea954f0ce0030438e47ec9659848) | workspaces! activity log! |
| [0.0.14.1](https://github.com/zero01101/openOutpaint/commit/6bc3043fc34bde27f33c536fb3987d799371c531) | custom alert notifications, autozoom on send, stamp mirror option |
| [0.0.15](https://github.com/zero01101/openOutpaint/commit/c0e936f2166e8d055a88a30911d57d7094a79a74) | base script support, instructPix2Pix image CFG param that needs to learn how to hide, stamp flip/mirror options, auto-layer-per-dream option, pretty crappy background delete option, ability to favorite images from batches returned |
| [0.0.15.1](https://github.com/zero01101/openOutpaint/commit/5fb01c901f36cb911299ce5bca2cdd6accbeed95) | fixes "send to" buttons for webUI gradio update, moves smooth rendering to config/options |
| [0.0.15.2](https://github.com/zero01101/openOutpaint/commit/64bc673f45bca1970280cb330b4116ec31ee87ed) | adds reset zoom buttons, fixes `save vis`/`vis to resource` buttons shoddily |
| [0.0.15.3](https://github.com/zero01101/openOutpaint/commit/05aa2bef5fd48d05cf5ae278510981e15dd05b02) | adds mirror button to select tool as well | 
| [20230708](https://github.com/zero01101/openOutpaint/commit/071ed031f188595cd1605df836e70b864e608670) | adds remedial lora support, controlnet in/outpaint, dynamic prompts, "sdxl support" which is currently terrible, change versioning style to dated (notes reflect latest dotted "build") |
| [20230715](https://github.com/zero01101/openOutpaint/commit/6461e3b9904216b77d2161fc7e2708c4ca7da1b4) | adds controlnet reference-only which is probably ill-advised |
| [20230812](https://github.com/zero01101/openOutpaint/commit/e5dfa4fa932bc69bdabac3cde668c39676973ae3) | adds option to automatically jump to requested "more" images via [`+`] button, option to respect updated prompts on same |
| [20230831](https://github.com/zero01101/openOutpaint/commit/4e3b11c5c34b4b4eda920d230916ad44bb67a89f) | adds [`DEL`] key shortcut to clear brushed masks, refiner model/switch param support |  
| [20231209](https://github.com/zero01101/openOutpaint/commit/89997ac1e1952bb8c1e5b7909ed3f3f98c14a1dd) | absolutely miniscule fix for + button localstorage value loading |
| [20231216](https://github.com/zero01101/openOutpaint/commit/5ab59ca7fa80c6e1e87f8dbf317174e77560ede1) | fixes keep unmasked blur/bg remove slider visibility on page (re)render, fixes resize handles/[277](https://github.com/zero01101/openOutpaint/issues/277) |
| [20230127](https://github.com/zero01101/openOutpaint/commit/4b9fbedcfd9d200614841b4787b8ba040cb1735d) | adds handy upscale-to-resource button |
| [20240302](https://github.com/zero01101/openOutpaint/commit/c81eeeb3024620d31b213c0343c9cdfc8f7a975b) | adds soft inpainting controls, removes deprecated face restoration option |
| [20240413](https://github.com/zero01101/openOutpaint/commit/f12703aa1bf2c3d5d35d97e406c198ee9adbcbf4) | hurriedly adds minimum viable scheduler selector |
| [20240427](https://github.com/zero01101/openOutpaint/commit/b5d89ab6856f1bf6bd921c50d200d03af9619370) | updates scheduler selector to API call | 
| [20240807](https://github.com/zero01101/openOutpaint/commit/70d7a5ce5c1ba831a534da890c8612cb1c75d141) | ha ha ha apparently controlnet deprecated the `input_image` param and i didn't notice | 
| [20240824](https://github.com/zero01101/openOutpaint/commit/e3ba498bdc145793f8e834001d723ead6d07c17c) | fixes repeated keypress, thanks and welcome back @seijihariki :D |
| [20240831](https://github.com/zero01101/openOutpaint/commit/2c5759e8fc958ec24358df8cba7fd2cc375833a5) | fixes [293](https://github.com/zero01101/openOutpaint/issues/293), adds enormous [select tool overhaul](https://github.com/zero01101/openOutpaint/pull/295) holy crap  (thanks @Metachs!) |