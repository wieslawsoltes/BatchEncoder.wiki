### Progress

* Add progress support for multi-threaded worker.
* Fix GetProgress for SSRC.

### Tools

* Add qaac support.
* Add lossyWAV support.
* Add support for tag transfer.
* Test all encoder and decoder tool combinations.

### Installer

* Create installer for command-line tools.
* Create README.pdf version of README.md.

### Decoders

* Fix decoder output format selected (currently crashes).
* DEC_AC3 is not working because no AC3 decoder is included in Aften.
* DEC_TAK is not working because TAK decoder is using pipes and the console output does not work.
