## v1.0

**UI**

* Ensure visible item in multi-threaded mode (keep track of highest item index).

**Worker**

* Test all combination of use read/write pipes and console output.
* Test all encoder and decoder tool combinations for encoding, decoding and transcoding.

**Progress**

* When trans-coding sum the decode+encode passes as one for the status progress.

**Tools**

* Add qaac support (all supported  formats).

**Installer**

## 1.1

**UI**

* Add drag and drop support for *.items, *.formats, *.format, *.options and *.presets files in main dialog.
* Add drag and drop support for *.formats and *.format files in configure formats dialog.
* Add drag and drop support for *.exe and *.progress (and *.dll) files in configure formats dialog.
* Add drag and drop support for *.presets file in configure presets dialog.
* Add load and save Format to Configure formats dialog.
* Add option to open and edit Presets from Configure formats dialog.

**Worker**

* Use write pipes for trans-coding whenever possible (requires tool support for input/output pipes).

**Progress**

* Fix two-pass progress for SSRC using GetProgress.

**Tools**

* Add ffmpeg encoder support (most of popular and supported audio codecs).
* Add ffmpeg decoder support (most of popular and supported audio codecs).
* Add ffmpeg decoder support (for selected video containers audio streams).

**Installer**

## v2.0

**UI**

**Worker**

**Progress**

**Tools**

* Add support for chaining tools together for each item (processing list associated with each item), can be used for re-sampling before encoding or tag transfer or other DSP processing.
* Add support for tags transfer.
* Add lossyWAV support.

**Installer**

* Create README.pdf version of README.md in the Cake build script.
* Create installer for command-line tools.
