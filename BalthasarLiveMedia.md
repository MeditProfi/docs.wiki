### Media files to use with VIDI Playout BalthasarLive templates

Acknowledgements to [Fedor Aptekarev](https://www.linkedin.com/in/fedor-aptekarev-b44147b8) for providing these demo medias. 

* [bkg_enter.mov](https://disk.yandex.ru/i/mccGprNqvg2fSQ) (131M – 00:00:03.50)
* [transit_1sec.mov](https://disk.yandex.ru/i/n9aBcB0QFKx95g) (8.3M – 00:00:01.40)
* [transit_2sec.mov](https://disk.yandex.ru/i/n9aBcB0QFKx95g) (16M – 00:00:02.62)
* [bkg_loop1.mov](https://disk.yandex.ru/i/oosiJJtOVyUBPg) (301M – 00:00:05.10)
* [bkg_loop2.mov](https://disk.yandex.ru/i/fMhcZygtUSC-qQ) (549M – 00:00:05.04)
* [bkg_loop3.mov](https://disk.yandex.ru/i/W3ttpGp-4R0rUQ) (237M – 00:00:03.24)

The media files are 1080i in QTRLE (Apple Animation) format for preserving the best quality. You can certainly recode it to h264 + separate alpha (mask) if the bitrate is too high for your hardware.

Put these files into `caspar/media` folder and change corresponding names in `caspar/macros/*.amcp`