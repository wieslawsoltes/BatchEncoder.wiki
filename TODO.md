### Worker

* Add option for multi-cpu/multi-core support.

### Decoders

* Fix decoder output format selected (currently crashes).
* DEC_AC3 is not working because no AC3 decoder is included in Aften.
* DEC_TAK is not working because TAK decoder is using pipes and the console output does not work.

### Progress

* Fix GetProgress for SSRC.

### Tools

* Add Opus support.
* Add qaac support.
* Add lossyWAV support.
* Add support for tag transfer.

### Installer

* Create installer for command-line tools.
* Create .pdf version of README.md.

### UI

* File list sorting.