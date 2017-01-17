## TODO

### Tools

* Add lossyWAV support: https://hydrogenaud.io/index.php/topic,112649.0.html
* Add Opus support: https://hydrogenaud.io/index.php/topic,113005.0.html
* Add support for tags.

### Decoders

* Fix decoder output format selected (currently crashes).
* DEC_AC3 is not working because no AC3 decoder is included in Aften.
* DEC_TAK is not working because TAK decoder is using pipes and the console output does not work.

### Worker

* Multi-cpu/multi-core support.

### Installer

* Create installer for command-line tools.

### Progress

* Fix GetProgress for SSRC.

### UI

* File list sorting.