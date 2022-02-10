This page is just for me documenting my progress for this project (v2). It is probably not useful for you unless if you're curios about what I've done since starting working on version 2.

## Setting up the development environment

- The project is being developed on [Arch Linux](https://archlinux.org/).
- Download & install Quartus Prime Lite (in Linux system):
  - The installation will be in a folder called `fpga-dev` (optional)
  - Download the program under "combined files" tab in this [download page](https://fpgasoftware.intel.com/?edition=lite)
  - Extract the files: `tar -xvf Quartus-lite-<version>-linux.tar`)
  - Run `setup.sh` bash script
  - Follow the installation process

## Setting up the project

- A quartus project was generated with a boilerplate code using the System Builder tool from Terisic. This tools can only be run on Windows OS so the project was generated there.
- The boilerplate project was committed in a new branch called `v2`.
- Then it was cloned and opened in Quartus Prime in the Linux machine.


