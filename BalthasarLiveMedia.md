### Media files to use with VIDI Playout BalthasarLive templates

Acknowledgements to [Fedor Aptekarev](https://www.linkedin.com/in/fedor-aptekarev-b44147b8) for providing these demo medias. 

* [bkg_enter.mov](https://www.dropbox.com/s/a2z00o3nl28krdq/bkg_enter.mov?dl=0) (131M – 00:00:03.50)
* [transit_1sec.mov](https://www.dropbox.com/s/xfbewsjuobnwe66/transit_1sec.mov?dl=0) (8.3M – 00:00:01.40)
* [transit_2sec.mov](https://www.dropbox.com/s/x4i475n2gahb9i8/transit_2sec.mov?dl=0) (16M – 00:00:02.62)
* [bkg_loop1.mov](https://www.dropbox.com/s/ped9p4h5v8zmij5/bkg_loop1.mov?dl=0) (301M – 00:00:05.10)
* [bkg_loop2.mov](https://www.dropbox.com/s/gngcwskyo6a5c5m/bkg_loop2.mov?dl=0) (549M – 00:00:05.04)
* [bkg_loop3.mov](https://www.dropbox.com/s/6mqxn962bxewkqk/bkg_loop3.mov?dl=0) (237M – 00:00:03.24)

The media files are 1080i in QTRLE (Apple Animation) format for preserving the best quality. You can certainly recode it to h264 + separate alpha (mask) if the bitrate is too high for your hardware.

Put these files into `caspar/media` folder and change corresponding names in `caspar/macros/*.amcp`