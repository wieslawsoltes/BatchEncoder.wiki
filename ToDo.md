## v1.0

**Worker**

* Test all combination of use read/write pipes and console output.
* Test all encoder and decoder tool combinations for encoding, decoding and transcoding.

**UI**

* Ensure visible item in multi-threaded mode (keep track of highest item index).

**Progress**

* When trans-coding sum the decode+encode passes as one for the status progress.

**Tools**

* Add qaac support (all supported  formats).

## vNext

**UI**

* Add load and save Format to Configure formats dialog.
* Add option to open and edit Presets from Configure formats dialog.

**Worker**

* Use write pipes for trans-coding whenever possible.

**Progress**

* Get two-pass progress for SSRC using GetProgress.

**Tools**

* Add support for tag transfer.
* Add support for chaining more that one tool together for each item (processing list associated with each item), can be used for re-sampling before encoding or tag transfer or other DSP processing.
* Add ffmpeg encoder support (all supported audio codecs).
* Add ffmpeg decoder support (all supported audio codecs).
* Add ffmpeg decoder support for video files.
* Add lossyWAV support.

**Installer**

* Create README.pdf version of README.md in the Cake build script.
* Create installer for command-line tools.
