### Progress

* Fix GetProgress for SSRC.
* When trans-coding on decode pass sum the decode+encode passes as one in the total progress-bar.

### Tools

* Update tool formats attribute to include all supported input extensions.
* Add qaac support (all formats, including ALAC).
* Add lossyWAV support.
* Add ffmpeg support (encoder AC3, decoder DTS-HD, TrueHD, E-AC3, AC3 and other).
* Deprecate Aften and use ffmpeg for AC3 encoding/decoding.
* Test all encoder and decoder tool combinations.
* Add support for tag transfer.

### Installer

* Create installer for command-line tools.
* Create README.pdf version of README.md.

### Decoders

* Fix decoder output format selected (currently crashes).
* DEC_AC3 is not working because no AC3 decoder is included in Aften.
* DEC_TAK is not working because TAK decoder is using pipes and the console output does not work.

### Worker

* Remove special case for wavpack and wvunpack when reading console text.