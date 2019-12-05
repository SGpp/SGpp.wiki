This page explains how to install and use the binaries we provide for
use with MATLAB as part of every SGpp [release](https://github.com/SGpp/SGpp/releases).
# Linux
1. Extract the SGpp archive to an arbitrary location, say
<tt>/PATH_TO_BINARIES</tt>.
2. Start MATLAB with the following environment variables:
```console
export LD_LIBRARY_PATH="/PATH_TO_BINARIES/matsgpp:$LD_LIBRARY_PATH"
export LD_PRELOAD="/usr/lib/x86_64-linux-gnu/libstdc++.so.6:$LD_PRELOAD"
matlab
```
3. Add <tt>/PATH_TO_BINARIES/matsgpp</tt> to the MATLAB search path, either by
changing to that directory or using <tt>pathtool</tt>.
4. Check if it works via <tt>sgpp.Grid.createLinearGrid(2)</tt>.
# Windows
1. Install MinGW:
    * Download <tt>mingw-w64-install.exe</tt> from the <a href="http://sourceforge.net/projects/mingw-w64/" target="_blank"> MinGW-w64 SourceForge page</a>.
    * Run the installer and select version at least 6.3.0 and the architecture `x86_64`.
    * Prepend <tt>C:\\PATH_TO_MINGW\\bin</tt> to the <tt>PATH</tt>
environment variable.
2. Extract the SGpp archive to an arbitrary location, say
<tt>C:\\PATH_TO_BINARIES</tt>.
3. Start MATLAB.
4. Add <tt>C:\\PATH_TO_BINARIES\matsgpp</tt> to the MATLAB search path, either by
changing to that directory or using <tt>pathtool</tt>.
5. Check if it works via <tt>sgpp.Grid.createLinearGrid(2)</tt>.

