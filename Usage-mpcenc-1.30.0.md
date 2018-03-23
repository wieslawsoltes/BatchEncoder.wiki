```
MPC Encoder 1.30.0 --stable-- (C) 1999-2009 Buschmann/Klemm/Piecha/MDT
Built Feb 26 2009 20:33:36

Usage:
  mpcenc [--options] <Input_File>
  mpcenc [--options] <Input_File> <Output_File>

Standard options:
  --silent         repress console messages                 (dflt: off)
  --verbose        increase verbosity                       (dflt: off)
  --deleteinput    delete Input_File after encoding         (dflt: off)
  --overwrite      overwrite existing Output_File           (dflt: off)
  --fade sec       fade in and out with 'sec' duration      (dflt: 0.0)

Profiles and Quality Scale:
  --thumb          (--quality 3.00)   low/medium quality    (~  90 kbps)
  --radio          (--quality 4.00)   medium quality        (~ 130 kbps)
  --standard       (--quality 5.00)   high quality  (dflt)  (~ 180 kbps)
  --extreme        (--quality 6.00)   excellent quality     (~ 210 kbps)
  --insane         (--quality 7.00)   excellent quality     (~ 240 kbps)

Examples:
  mpcenc inputfile.wav
  mpcenc inputfile.wav outputfile.mpc
  mpcenc --insane inputfile.wav outputfile.mpc
  mpcenc --silent --radio inputfile.wav outputfile.mpc

For further information use the --longhelp option.
```