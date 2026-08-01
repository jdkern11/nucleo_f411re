# Set up
I followed [this guide](https://www.purplealienplanet.com/node/69) for the inital setup.

List of commands:
1. `sudo apt-get install build-essential`
1. `sudo apt-get install gcc-arm-none-eabi gdb-arm-none-eabi`
1. `sudo apt-get install openocd git cmake unzip libusb-1.0-0-dev pkg-config`
1. `git clone https://github.com/texane/stlink.git &&  cd stlink && make release && cd build/Release && sudo make install`
1. `cd ../../..`
1. Cloned this [codebase](git@github.com:javokhirt/stm32-bare-metal.git) and copied the 01-led-toggle code.
1. I am using WSL, so in administrator powershell, I had to run:
    1. `winget install dorssel.usbipd`
    1. `usbipd list`
    1. `usbipd bind --busid 1-3`
        - 1-3 might be different for you, I grabbed from usbipd list after finding one that stated STM.
    1. `usbipd attach --wsl --busid 1-3`
1. `make install`
