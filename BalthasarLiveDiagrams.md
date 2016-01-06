### VIDI Playout BalthasarLive Director

![VIDI Playout BalthasarLive usage diagram (draft)](https://github.com/MeditProfi/docs/wiki/images/VIDI.Playout.BalthasarLive.partial.diagram.png)

This diagram represents the tested configuration (solid line shapes) and also a possible extension of that configuration (dashed line shapes) to provide support for more simultaneous RTMP streams output and more flexible template execution scenarios.

All RTMP streams (including SDI inputs encoded to RTMP by SDIrecorder server) are routed to the IP-streams Multiview server and displayed to the staff in the Master Control Room (MCR). It's generally a good idea to add SDI by multiples of 4 as DeckLink Quad cards having 4 SDI inputs each are being used for SDI input.

The following picture shows the IP-streams Multiview web-UI with 8x active SDI inputs with the corresponding shortcut keys and routing controls. First two SDI inputs are routed to the neighbouring nginx-rtmp-module server and duplicated in the EXT (bottom) line. There are no active RTMP streams in this picture.
![IP-streams Multiview UI](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/multiview-SDI-and-IP.jpg)

VIDI Playout BalthasarLive Director provides web interface to control a group of CasparCG BalthasarLive servers. There are two types of CasparCG BalthasarLive servers:
* __BalthasarLive Template Engine__ – has 4 SDI inputs, a Fill+Key output for keying over PGM and a Preview output.
* __BalthasarLive Fill+Audio Engine__ – has 4 SDI outputs only and is used to output RTMP stream fullscreen. This output is usually also used for de-embedding and mixing audio.

![BalthasarLive SDI keying diagram](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/VIDI.Playout.BalthasarLive.SDI.keying.png)

VIDI Playout BalthasarLive Director v1.0.4 allows simultaneous control of 2x Template Engines and 1 or 2 Fill+Audio Engine.

When operator chooses a template and selects RTMP streams for any template input – the very same stream is simultaneously started using the first vacant Fill+Audio SDI output. This output is used for audio mixing and audio delay compensation.

![BalthasarLive Director UI](https://raw.githubusercontent.com/wiki/MeditProfi/docs/images/VIDI.Playout.BalthasarLive.Director.UI.png)

### Hardware configuration
We have tested the following hardware configurations:

* __BalthasarLive Template Engine__ – has 4 SDI inputs, a Fill+Key output for keying over PGM and a Preview output. We've tested two different configurations:

  * The more **expensive** one:

    |QTY| Hardware            | used for        |
    |---|---------------------|-----------------|
    | 1 | nVidia Quadro K5200 | GPU processing  |
    | 1 | DeckLink Quad       | 4x SDI input    |
    | 1 | DeckLink 4K Extreme | Fill+Key output |
    | 1 | DeckLink SDI 4K     | SDI Preview (UI)|
    
  * The **cheaper** one:

    |QTY| Hardware                            | used for        |
    |---|-------------------------------------|-----------------|
    | 1 | nVidia Quadro K5200                 | GPU processing  |
    | 1 | DeckLink Quad                       | 4x SDI input    |
    | 1 | DeckLink 4K Extreme                 | Fill+Key output |
    | 1 | DeckLink HDMI-to-SDI mini converter | SDI Preview (UI)|
    
  Both work fine, but the stability & overall quality of the Preview SDI output with the DeckLink SDI 4K is higher.
  
* __BalthasarLive Fill+Audio Engine__.

    |QTY| Hardware            | used for        |
    |---|---------------------|-----------------|
    | 1 | nVidia Quadro K5200 | GPU processing  |
    | 1 | DeckLink Quad       | 4x SDI output   |
