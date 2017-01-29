### Worker

* Use write pipes for trans-coding whenever possible.
* Test all combination of use read/write pipes and console output.

### UI

* Ensure visible item in multi-threaded mode (keep track of highest item index).

### Progress

* When trans-coding sum the decode+encode passes as one for the status progress.
* Get two-pass progress for SSRC using GetProgress.

### Tools

* Add support for chaining more that one tool together for each item (processing list associated with each item), can be used for re-sampling before encoding or tag transfer or other DSP processing.
* Test all encoder and decoder tool combinations.
* Add qaac support (all supported  formats).
* Add ffmpeg encoder support (AC3 and other supported codecs).
* Add ffmpeg decoder support (DTS-HD, TrueHD, E-AC3 and other supported codecs).
* Add ffmpeg decoder support for video files.
* Add lossyWAV support.
* Add support for tag transfer.

### Installer

* Create README.pdf version of README.md in the Cake build script.
* Create installer for command-line tools.
