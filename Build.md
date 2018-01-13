# Prerequisites

```
git clone https://github.com/wieslawsoltes/BatchEncoder.git
cd BatchEncoder
git submodule update --init --recursive
```

# Install Visual Studio 2017

* [VS 2017](https://www.visualstudio.com/pl/downloads/)

# Windows 7 SDK

For Windows XP compatibility program is compiled using `Platform Toolset` for `Visual Studio 2017 - Windows XP (v141_xp)`.

For more details please read [Configuring Programs for Windows XP](https://msdn.microsoft.com/en-us/library/jj851139.aspx).

# Build Solution
```
Open BatchEncoder.sln in Visual Studios 2017 or above.
```

# Dependencies

* [MfcToolkit](https://github.com/wieslawsoltes/MfcToolkit)
* [AvsDec](https://github.com/wieslawsoltes/AvsDec)
* [TinyXml-2 v5.0.1](https://github.com/leethomason/tinyxml2)
* [Lua v5.3.4](http://www.lua.org/ftp/)
* [sol2 v2.18.7](https://github.com/ThePhD/sol2)