* Program configuration files are stored in `%appdata%\BatchEncoder` folder for installed version.
* Downloaded tool are stored in `%appdata%\BatchEncoder\tools` folder for installed version.
* To enable portable mode create empty file name `BatchEncoder.portable` in same directory as `BatchEncoder.exe` file.
* Program configuration files are stored in `.\BatchEncoder` folder for portable version.
* Downloaded tool are stored in `.\BatchEncoder\tools` folder for portable version.
* System registry is not used to store program settings. 
* Configuration file are in `XML` text format with `UTF-8` encoding.

Files extensions:

* .xml - Any configuration file
* .options - Program options
* .formats - Encoder and decoder formats definition
* .format - Encoder and decoder format definition
* .presets - Predefined format presets definition
* .tools - Encoder and decoder tools definition
* .tool - Encoder and decoder tool definition
* .items - Input file items
* .progress - Progress function Lua scripts
* .language - Language translation strings

Use only UTF-8 compatible text editors (e.g. Notepad) to edit xml configuration files.

# Default configuration files

The default configuration files can be found [here](https://github.com/wieslawsoltes/BatchEncoder/tree/master/config).