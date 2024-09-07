# Getting started

## Installing docker
Install docker with your package manager like apt, brew, pacman, etc like `pacman -S docker`

## Building images
Use the docker make targets like `make docker-server-debug` for building docker images.This will build a image with name like _bombsquad_server_debug_.

**Note:** _Currently audio for gui builds is not wired up and the image will fail to run with audio.To combat this we can disable audio by changing the BA_ENABLE_AUDIO macro at src/ballistica/shared/buildconfig/buildconfig_cmake.h#L52 to 0_
`#define BA_ENABLE_AUDIO 0`

## Running containers
We can check the name of images with `docker images` and run them with `docker run -it bombsquad_server_debug`
### GUI builds 
We need to provide some env variables and volumes to the x11 server(this will also work with wayland)
`sudo xhost +` to allow docker to access the display and then
```
docker run -it -e DISPLAY=$DISPLAY \
                 -e PULSE_SERVER=unix:/run/user/1000/pulse/native \
                 -v /tmp/.X11-unix:/tmp/.X11-unix \
                 -v /run/user/1000/pulse:/run/user/1000/pulse \
                 --privileged=true --device /dev/snd:/dev/snd \
                 bombsquad_gui_release
```
