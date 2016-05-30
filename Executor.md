Different script type need different executors. Following are executors current supported.

## Current supported executor ##

### luaexec ###

This is the default lua executor of Lunar.

1. Get Util project from [Util: Cross-platform C++ library](https://github.com/joshua-meng/Util)

2. Build luaexec follow the README.MD of Util. 

3. luaexec is a lua script executor which contains basic lua & extensions (file, memory, net, process, regex, thread, csv, matrix).

Detailed information of luaexec can be found in [Lua Extension](https://github.com/joshua-meng/Util/wiki/Lua-Extension).

### python ###

Python 2 & 3 are both supported, you should decide which one should be used in Lunar, modify extension.lua to support it.

MacOS and Linux have python installed. Windows users can install python from [python.org](https://www.python.org/). 

### octave ###

[Octave](https://www.gnu.org/software/octave/) is supported by Lunar, install it and set the bin path to environment variable. 