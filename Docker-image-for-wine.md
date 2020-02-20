Image: codehz/wine:bdlauncher-runtime

***
Usage:

0. Make sure your user id is 1000 (Due to docker restrictions, the user id must match）
1. Download and extract official BDS to a folder
2. Download and extract this launcher from [releases](https://github.com/codehz/wine-bdlauncher/releases/latest)
(PS: You can use `tar xvf pkg.tar.xz -C <bds folder> --strip 1` to extract files)
3. Run it via docker cli, example: `docker run --rm -ti -p 19132:19132/udp -v <bds folder>:/data codehz/wine:bdlauncher-runtime`

***

FAQ
----
Q: Why use volume instead of package everything to image?<br>
A: Because the config files and level storage are mutable and cannot simply be mounted... And if you really want to package them, you can simply use custom dockerfile.