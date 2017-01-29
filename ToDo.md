### Worker

* Use write pipes for trans-coding whenever possible.
* Test all combination of use read/write pipes and console output.

### UI

* Ensure visible item in multi-threaded mode (keep track of highest item index).

### Progress

* Fix GetProgress for SSRC.
* When trans-coding on decode pass sum the decode+encode passes as one in the total progress-bar.

### Tools

* Add qaac support (all supported  formats).
* Add ffmpeg encoder support (AC3 and other supported codecs).
* Add ffmpeg decoder support (DTS-HD, TrueHD, E-AC3 and other supported codecs).
* Add ffmpeg decoder support for video files.
* Add lossyWAV support.
* Test all encoder and decoder tool combinations.
* Add support for tag transfer.

### Installer

* Create README.pdf version of README.md in the Cake build script.
* Create installer for command-line tools.
