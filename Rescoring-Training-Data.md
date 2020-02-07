## Rescorer

The rescorer binary is a special compile of lc0, which you can clone from Tilps' fork of lc0.

```
git clone -b rescore_tb --recurse-submodules https://github.com/Tilps/lc0 rescorer
```

## Setup for compilation

I have a virtualenv for compiling lc0. Here are the requirements you can feed to pip. For more info on compiling lc0, check the lc0 github repo.

```
meson==0.52.1
ninja==1.9.0.post1
pkg-resources==0.0.0
```
## Building

Hopefully everything is configured properly and you can just go to the source directory and type

```
./build.sh
```

After much downloading of protobuf and compiling, a lc0 binary should be in 