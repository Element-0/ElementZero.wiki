***
Usage:

0. Make sure your user id is 1000 (Due to docker restrictions, the user id must match)
1. Download and extract the official BDS software (WINDOWS VERSION) https://www.minecraft.net/en-us/download/server/bedrock/ to a folder
2. Download and extract the `ElementZero-*-win64.tar.zst` from [releases](https://github.com/codehz/wine-bdlauncher/releases/latest) to the folder that you extracted the BDS software to 
(PS: You can use `tar xvf ElementZero-*-win64.tar.zst -C <bds folder> --strip-components 1` to extract files)
3. Run it via docker cli, example: `docker run --rm -ti -p 19132:19132/udp -v <bds folder>:/data codehz/wine:bdlauncher-runtime`

------

## For Docker compose
suggested by [@IvanTurgenev](https://github.com/IvanTurgenev), you need replace the path to real one

```yaml
version: "2"
services:
  bedrockmod:
    image: codehz/wine:bdlauncher-runtime
    container_name: bedrockmod
    volumes:
      - /home/<userName>/bedrockmod:/data
    network_mode: host
    restart: unless-stopped
    stdin_open: true
    tty: true
```



***

FAQ
----
Q: Why use volume instead of package everything to image?<br>
A: Because the config files and level storage are mutable and cannot simply be mounted... And if you really want to package them, you can simply use custom dockerfile.