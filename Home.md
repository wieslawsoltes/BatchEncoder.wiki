## TODO

### Tools

* Add Opus support: 
    * https://wiki.xiph.org/Opus_Recommended_Settings
    * http://wiki.hydrogenaud.io/index.php?title=Opus
    * https://hydrogenaud.io/index.php/topic,113009.0.html
    * https://sourceforge.net/projects/muldersoft/files/Opus%20Tools/
    * http://forum.doom9.org/showthread.php?p=1784913#post1784913
* Add qaac support:
    * https://sites.google.com/site/qaacpage/home
    * https://sites.google.com/site/qaacpage/cabinet
* Add lossyWAV support:
    * https://hydrogenaud.io/index.php/topic,112649.0.html
* Add support for tag transfer.

### Decoders

* Fix decoder output format selected (currently crashes).
* DEC_AC3 is not working because no AC3 decoder is included in Aften.
* DEC_TAK is not working because TAK decoder is using pipes and the console output does not work.

### Worker

* Add option for multi-cpu/multi-core support.

### Installer

* Create installer for command-line tools.

### Progress

* Fix GetProgress for SSRC.

### UI

* File list sorting.