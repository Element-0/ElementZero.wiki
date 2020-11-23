# Install using wine (Without docker)

**Not recommended. For advanced users only.**

0. Install wine (>5.x)
1. Copy normal vcruntime140_1,vcruntime140 from normal windows 10 machine
2. Set environment variable <br>
`WINEDLLOVERRIDES="vcruntime140_1,vcruntime140=n;mscoree,mshtml,explorer.exe,winemenubuilder.exe,services.exe,playplug.exe=d"`<br>
`WINEDEBUG=-all`<br>
_you can put them to a launch script_
3. Download and extract official bds (**WINDOWS VERSION**) https://www.minecraft.net/en-us/download/server/bedrock/
4. Download and extract the `ElementZero-*-win64.tar.zst` from [releases](https://github.com/codehz/wine-bdlauncher/releases/latest) to the folder that you extracted the BDS to 
(PS: You can use `tar xvf ElementZero-*-win64.tar.zst -C <bds folder> --strip-components 1` to extract files)
5. `wine64 bedrock_server_mod.exe`