| Name         | Extension  | Version         | Executable        | In Pipe  | Out Pipe | Progress function                 |
|--------------|------------|-----------------|-------------------|----------|----------|-----------------------------------|
| SSRC         | WAV        | 1.33            | ssrc.exe          | no       | no       | GetProgress_SsrcEnc.progress      |
| LAME         | MP3        | 3.100           | lame.exe          | yes      | yes      | GetProgress_LameEnc.progress      |
| MPCENC       | MPC        | 1.30.0          | mpcenc.exe        | yes      | no       | GetProgress_MpcEnc.progress       |
| FAAC         | AAC        | 1.28-mod        | faac.exe          | yes      | no       | GetProgress_FaacEnc.progress      |
| QAAC         | AAC        | 2.64            | qaac.exe          | yes      | no       | GetProgress_QaacEnc.progress      |
| QAAC         | M4A        | 2.64            | qaac.exe          | yes      | no       | GetProgress_QaacEnc.progress      |
| NEROAACENC   | M4A        | 1.5.4           | neroAacEnc.exe    | yes      | no       | - none -                          |
| NEROAACENC   | MP4        | 1.5.4           | neroAacEnc.exe    | yes      | no       | - none -                          |
| OPUSENC      | OPUS       | 1.2.1-35        | opusenc.exe       | yes      | no       | GetProgress_OpusEnc.progress      |
| OGGENC       | OGG        | 2.88            | oggenc2.exe       | yes      | no       | GetProgress_OggEnc.progress       |
| AFTEN        | AC3        | git-2009122     | aften.exe         | yes      | no       | GetProgress_AftenEnc.progress     |
| FFMPEG       | AC3        | 3.4             | ffmpeg.exe        | yes      | yes      | - none -                          |
| FLAC         | FLAC       | 1.3.2           | flac.exe          | yes      | no       | GetProgress_FlacEnc.progress      |
| WAVPACK      | WV         | 5.1.0           | wavpack.exe       | no       | no       | GetProgress_WavPackEnc.progress   |
| LA           | LA         | 0.4b            | la.exe            | yes      | no       | GetProgress_LaEnc.progress        |
| MAC          | APE        | 4.18            | mac.exe           | no       | no       | GetProgress_MacEnc.progress       |
| OFR          | OFR        | 5.100           | ofr.exe           | yes      | no       | GetProgress_OfrEnc.progress       |
| TTA          | TTA        | 2.3             | tta.exe           | yes      | no       | GetProgress_TtaEnc.progress       |
| TAKC         | TAK        | 2.3.0           | takc.exe          | yes      | no       | - none -                          |
| FFDCAENC     | DTS        | 2.1.3           | ffdcaenc.exe      | yes      | yes      | GetProgress_FFdcaEnc.progress     |
| EAC3TO       | AC3        | 3.34            | eac3to.exe        | no       | no       | GetProgress_Eac3toEnc             |
| EAC3TO       | DTS        | 3.34            | eac3to.exe        | no       | no       | GetProgress_Eac3toEnc             |
| REFALAC      | M4A        | 1.64            | refalac.exe       | yes      | no       | GetProgress_RefalacEnc.progress   |
| TWOLAME         | [http://www.rarewares.org/mp3-others.php#twolame](http://www.rarewares.org/mp3-others.php#twolame)                                  |