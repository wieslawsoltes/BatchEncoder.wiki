### UI

* Ensure visible item in multi-threaded mode (keep track of highest item index).

### Tools

* Add qaac support (all supported  formats).
* Add ffmpeg encoder support (AC3 and other supported codecs).
* Add ffmpeg decoder support (AC3, DTS-HD, TrueHD, E-AC3 and other supported codecs).
* Add lossyWAV support.
* Test all encoder and decoder tool combinations.
* Add support for tag transfer.
* Fix TAK decoder (TAK decoder is using pipes and the console output does not work).

### Progress

* Fix GetProgress for SSRC.
* When trans-coding on decode pass sum the decode+encode passes as one in the total progress-bar.

### Installer

* Create README.pdf version of README.md in the Cake build script.
* Create installer for command-line tools.

### Worker

* Use write pipes for trans-coding whenever possible.

### Wine

* Investigate possibility of using https://www.winehq.org/docs/winelib-guide/mfc for Linux builds.
