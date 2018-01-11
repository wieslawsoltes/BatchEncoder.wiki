```
usage: AvsDec [option] <...>
option:
        [-d] Decode avisynth audio stream to raw audio file
        examples:
        AvsDec -d <input.avs> [<output.raw>]
        AvsDec -d <input.avs> - > <output.raw>

        [-i] Show wav file header info
        examples:
        AvsDec -i <input.wav>

        [-s] Split multi-channel WAV file into single channel WAV files
        examples:
        AvsDec -s <input.wav> [<OutputPath>]
        AvsDec -s - [<OutputPath>] < <input.wav>
```