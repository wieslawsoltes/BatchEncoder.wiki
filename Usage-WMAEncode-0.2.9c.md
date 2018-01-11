```
WMAEncode.exe ver.0.2.9c: command-line interface to MS WMA encoder (uses Windows Media Format runtime)

Usage:
        WMAEncode <input> [output] [options]
        <input>: .WAV PCM file; "-" means stdin
        output: output file (stdout not allowed)
Options:
        --quality <n>, -q <n>: set VBR quality; n = (10,25,50,75,90,98)
        --bitrate <n>, -b <n>: set bitrate to <n> kbps

type WMAEncode --help for a complete list of options
```

```
Usage:
        WMAEncode <input> [output] [options]
        <input>: .WAV PCM file; "-" means stdin
        output: output file (stdout not allowed)
Options:
        --quality <n>, -q <n>: set VBR quality; n = (10,25,50,75,90,98)
        --bitrate <n>, -b <n>: set bitrate to <n> kbps (default = 128)
        --codec, -c:           select codec
                standard,     std - WMA standard (default)
                professional, pro - WMA professional
                lossless,     lsl - WMA lossless
                voice             - WMA voice
        --mode, -m:            select encoding mode
                cbr      - CBR (default)
                cbr2pass - CBR two-pass
                vbr      - VBR (quality-based)
                vbr2pass - VBR two-pass (bitrate-based)
        --out-samplerate n:    choose output format with n samples per second
        --out-channels n:      choose output format with n channels
        --out-bitdepth n:      choose output format with n bits per sample
        --ignorelength, -i:    ignore length in WAV header
        --bufferstdin:         buffer data from stdin for 2pass encoding in RAM
                (the encoder buffers all input data in RAM. Not recommended!)
Options for raw PCM input:
        --raw:                 input is raw PCM data (headerless)
        --raw-samplerate:      sample rate (default = 44100)
        --raw-channels:        number of channels (default = 2)
        --raw-bitdepth:        bit depth (default = 16)
Other options:
        --priority, --nice:    set low priority
        --silent, -s:          suppress progress messages
        --print-formats:       print all available codecs and formats
        --help, -h:            show this text
Tagging options:
        --title <x>, --tracknumber <x>, --artist <x>, --album <x>,
        --year <x>, --genre <x>, --composer <x>, --albumartist <x>,
        --discnumber <x>, --comment <x>  or --tag <name>=<value>
```