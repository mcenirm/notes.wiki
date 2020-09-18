## macOS and XQuartz and Docker for Mac

TODO figure out how to get the "xhost +«IPADDR»" working correctly

```shell
# allow network connections
defaults write org.macosforge.xquartz.X11 nolisten_tcp -boolean false
```

restart quartz

```shell
export DISPLAY=:0
# disable authentication temporarily
xhost +
docker run --rm -it -e DISPLAY=host.docker.internal:0 image_with_xterm xterm
```

* [cschiewek/x11_docker_mac.md](https://gist.github.com/cschiewek/246a244ba23da8b9f0e7b11a68bf3285)
* [paul-krohn/docker_x11_macOS.md](https://gist.github.com/paul-krohn/e45f96181b1cf5e536325d1bdee6c949)


## interesting volume drivers

* [Horcrux](https://github.com/muthu-r/horcrux) - make version controlled copies of databases, etc for development
* [ContainX/docker-volume-netshare](https://github.com/ContainX/docker-volume-netshare) - NFS and CIFS shares as volumes
* [REX-Ray](https://github.com/rexray/rexray) - IaaS-specific storage services as volumes
