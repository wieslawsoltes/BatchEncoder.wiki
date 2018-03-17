| Name         | Extension  | Version         | Executable        | In Pipe  | Out Pipe | Progress function                 |
|--------------|------------|-----------------|-------------------|----------|----------|-----------------------------------|
| SSRC         | WAV        | 1.33            | ssrc.exe          | no       | no       | GetProgress_SsrcEnc.lua           |
| LAME         | MP3        | 3.100           | lame.exe          | yes      | yes      | GetProgress_LameEnc.lua           |
| MPCENC       | MPC        | 1.30.0          | mpcenc.exe        | yes      | no       | GetProgress_MpcEnc.lua            |
| FAAC         | AAC        | 1.28-mod        | faac.exe          | yes      | no       | GetProgress_FaacEnc.lua           |
| QAAC         | AAC        | 2.64            | qaac.exe          | yes      | no       | GetProgress_QaacEnc.lua           |
| QAAC         | M4A        | 2.64            | qaac.exe          | yes      | no       | GetProgress_QaacEnc.lua           |
| NEROAACENC   | M4A        | 1.5.4           | neroAacEnc.exe    | yes      | no       | - none -                          |
| NEROAACENC   | MP4        | 1.5.4           | neroAacEnc.exe    | yes      | no       | - none -                          |
| OPUSENC      | OPUS       | 1.2.1-35        | opusenc.exe       | yes      | no       | GetProgress_OpusEnc.lua           |
| OGGENC       | OGG        | 2.88            | oggenc2.exe       | yes      | no       | GetProgress_OggEnc.lua            |
| AFTEN        | AC3        | git-2009122     | aften.exe         | yes      | no       | GetProgress_AftenEnc.lua          |
| FFMPEG       | AC3        | 3.4             | ffmpeg.exe        | yes      | yes      | - none -                          |
| FLAC         | FLAC       | 1.3.2           | flac.exe          | yes      | no       | GetProgress_FlacEnc.lua           |
| WAVPACK      | WV         | 5.1.0           | wavpack.exe       | no       | no       | GetProgress_WavPackEnc.lua        |
| LA           | LA         | 0.4b            | la.exe            | yes      | no       | GetProgress_LaEnc.lua             |
| MAC          | APE        | 4.18            | mac.exe           | no       | no       | GetProgress_MacEnc.lua            |
| OFR          | OFR        | 5.100           | ofr.exe           | yes      | no       | GetProgress_OfrEnc.lua            |
| TTA          | TTA        | 2.3             | tta.exe           | yes      | no       | GetProgress_TtaEnc.lua            |
| TAKC         | TAK        | 2.3.0           | takc.exe          | yes      | no       | - none -                          |
| FFDCAENC     | DTS        | 2.1.3           | ffdcaenc.exe      | yes      | yes      | GetProgress_FFdcaEnc.lua          |
| EAC3TO       | AC3        | 3.34            | eac3to.exe        | no       | no       | GetProgress_Eac3toEnc             |
| EAC3TO       | DTS        | 3.34            | eac3to.exe        | no       | no       | GetProgress_Eac3toEnc             |
| REFALAC      | M4A        | 1.64            | refalac.exe       | yes      | no       | GetProgress_RefalacEnc.lua        |
| TWOLAME      | MP2        | 0.3.13          | twolame.exe       | no       | no       | GetProgress_TwoLAME.lua           |
| WAVSPLIT     | AVS        | 2.4             | WavSplit.exe      | no       | no       | GetProgress_WavSplit.lua            |