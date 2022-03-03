This page is just for me documenting my progress for this project (v2). It is probably not useful for you unless if you're curios about what I've done since starting working on version 2.

## Setting up the development environment

- The project is being developed on [Arch Linux](https://archlinux.org/).
- Download & install Quartus Prime Lite (in Linux system):
  - The installation will be in a folder called `fpga-dev` (optional)
  - Download the program under "combined files" tab in this [download page](https://fpgasoftware.intel.com/?edition=lite)
  - Extract the files: `tar -xvf Quartus-lite-<version>-linux.tar`)
  - Run `setup.sh` bash script
  - Follow the installation process

## ModelSim on Linux (Arch Linux)

ModelSim software requires both 64 and 32-bit libraries, so an error might be displayed on the terminal when trying to run ModelSim (`vsim`) due to missing libraries. I'm an Arch Linux user, so installing the following 32-bit packages ([enable multilib first](https://wiki.archlinux.org/title/Official_repositories#multilib)) solved the problem ([reference](https://gist.github.com/dries007/36c31fb8b2d712dfb41c6709f16e6e66)):

```bash
sudo pacman -S --needed lib32-expat lib32-fontconfig lib32-freetype2 lib32-glibc lib32-gtk2 lib32-libcanberra lib32-libpng lib32-libpng12 lib32-libice lib32-libsm lib32-util-linux lib32-ncurses lib32-zlib lib32-libx11 lib32-libxau lib32-libxdmcp lib32-libxext lib32-libxft lib32-libxrender lib32-libxt lib32-libxtst
```

## Setting up the project

- A quartus project was generated with a boilerplate code using the System Builder tool from Terisic. This tools can only be run on Windows OS so the project was generated there.
- The boilerplate project was committed in a new branch called `v2`.
- Then it was cloned and opened in Quartus Prime in the Linux machine.


