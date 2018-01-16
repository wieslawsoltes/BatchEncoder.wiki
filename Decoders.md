| Name         | Extension  | Version         | Executable        | In Pipe  | Out Pipe | Progress function                 |
|--------------|------------|-----------------|-------------------|----------|----------|-----------------------------------|
| LAME         | MP1        | 3.100           | lame.exe          | yes      | yes      | GetProgress_LameDec.lua           |
| LAME         | MP2        | 3.100           | lame.exe          | yes      | yes      | GetProgress_LameDec.lua           |
| LAME         | MP3        | 3.100           | lame.exe          | yes      | yes      | GetProgress_LameDec.lua           |
| MPCDEC       | MPC        | 1.0             | mpcdec.exe        | no       | no       | GetProgress_MpcDec.lua            |
| MPCDEC       | MPP        | 1.0             | mpcdec.exe        | no       | no       | GetProgress_MpcDec.lua            |
| MPCDEC       | MP+        | 1.0             | mpcdec.exe        | no       | no       | GetProgress_MpcDec.lua            |
| FAAD         | AAC        | faad2-20100614  | faad.exe          | no       | yes      | GetProgress_FaadDec.lua           |
| QAAC         | AAC        | 2.64            | qaac.exe          | no       | no       | GetProgress_QaacDec.lua           |
| QAAC         | M4A        | 2.64            | qaac.exe          | no       | no       | GetProgress_QaacDec.lua           |
| NEROAACDEC   | MP4        | 1.5.1           | neroAacDec.exe    | no       | yes      | - none -                          |
| NEROAACDEC   | M4A        | 1.5.1           | neroAacDec.exe    | no       | yes      | - none -                          |
| OPUSDEC      | OPUS       | 1.2.1-35        | opusdec.exe       | yes      | no       | GetProgress_OpusDec.lua           |
| OGGDEC       | OGG        | 1.10.1          | oggdec.exe        | no       | no       | GetProgress_OggDec.lua            |
| FLAC         | FLAC       | 1.3.2           | flac.exe          | yes      | no       | GetProgress_FlacDec.lua           |
| WVUNPACK     | WV         | 5.1.0           | wvunpack.exe      | no       | no       | GetProgress_WvUnpackDec.lua       |
| LA           | LA         | 0.4b            | la.exe            | yes      | no       | GetProgress_LaDec.lua             |
| MAC          | APE        | 4.18            | mac.exe           | no       | no       | GetProgress_MacDec.lua            |
| MAC          | MAC        | 4.18            | mac.exe           | no       | no       | GetProgress_MacDec.lua            |
| OFR          | OFR        | 5.100           | ofr.exe           | yes      | no       | GetProgress_OfrDec.lua            |
| TTA          | TTA        | 2.3             | tta.exe           | no       | yes      | GetProgress_TtaDec.lua            |
| TAKC         | TAK        | 2.3.0           | takc.exe          | no       | yes      | - none -                          |
| FFMPEG       | AC3        | 3.4             | ffmpeg.exe        | yes      | yes      | - none -                          |
| FFMPEG       | EAC3       | 3.4             | ffmpeg.exe        | yes      | yes      | - none -                          |
| FFMPEG       | DTS        | 3.4             | ffmpeg.exe        | yes      | yes      | - none -                          |
| FFMPEG       | DTSHD      | 3.4             | ffmpeg.exe        | yes      | yes      | - none -                          |
| FFMPEG       | TRUEHD     | 3.4             | ffmpeg.exe        | yes      | yes      | - none -                          |
| FFMPEG       | MKA        | 3.4             | ffmpeg.exe        | yes      | yes      | - none -                          |
| AVSDEC       | AVS        | 2.3             | AvsDec.exe        | no       | no       | GetProgress_AvsDec.lua            |
| REWAVI       | AVS        | 0.06            | rewavi.exe        | no       | yes      | GetProgress_ReWaviDec.lua         |
| REWAVI       | AVI        | 0.06            | rewavi.exe        | no       | yes      | GetProgress_ReWaviDec.lua         |