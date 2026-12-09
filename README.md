# PicoGUS on Raspberry Pi Pico 2 and LiPPERT PC/104

This experimental adaptation of [Ian Scott (polpo)'s PicoGUS](https://github.com/polpo/picogus) targets Raspberry Pi Pico 2 (RP2350). The firmware baseline is [upstream v4.2.0, commit 41a3b97](https://github.com/polpo/picogus/tree/41a3b97691ec90f28a144c7baa7751d7f17e15d0). This is an independent hardware experiment. The original authors retain credit for their work.

The project started after suspected timing issues on a PC/104 ISA test system. Switching to Pico 2 let us investigate clock margin. The cause of the original symptoms remains open. The tester reports that an earlier 360 MHz build initialized on the LiPPERT PC/104 and that DOOM ran as usual in Sound Blaster mode. Hardware validation of the two exact UF2 files in this repository is pending. GUS music and DMA reliability remain open test items.

## Hardware and firmware

The LiPPERT test system uses the compact PC/104 PicoGUS board designed by **masteries**. [Board description and photos by masteries on AmiBay](https://www.amibay.com/threads/picogus-suitable-for-pc-104-standard-isa-and-low-profile-isa-new-batch-rev-1-1-2.2452578/).

- Test host: LiPPERT Cool LiteRunner 2, board marking S-104 CLR-K802-000. [Board technical manual, external mirror](https://manualzz.com/doc/html/37187184/lippert-cool-literunner-2-pc-104-cpu-board-technical-manual). [Private testbench project, access required](https://github.com/bonkersk1/diagnosekoffer).
- [PicoGUS upstream hardware and schematics](https://github.com/polpo/picogus/tree/v4.2.0/hw), [upstream DOS initialization utility](https://github.com/polpo/picogus/tree/v4.2.0/pgusinit), [Raspberry Pi Pico 2](https://www.raspberrypi.com/products/raspberry-pi-pico-2/).
- Test configuration: GUS I/O base 0x240, IRQ 5, DMA 1.
- [350 MHz firmware for Pico 2](firmware/PicoGUS-4.2.0-Pico2-350MHz.uf2) and [matching firmware source archive](source/picogus-pico2-350MHz-source.tar.xz). The archive includes sw/, common/, pgusinit/, the populated firmware dependencies, upstream README and archived build notes. The timer-lock experiment is excluded from this build.
- The archived build notes record a successful six-mode build. The 350 MHz UF2 SHA-256 is `f61f433f8ad5ee7d2b29155075683ce9842e2cb6dcb398e830aa32b03d2907b5`.
- [360 MHz firmware for Pico 2](firmware/PicoGUS-4.2.0-Pico2-360MHz.uf2) and [source patch for the 350 MHz archive](source/picogus-pico2-360MHz.patch). The 360 MHz UF2 SHA-256 is `6e0717e738351c8cdc5cc23c1934544a2e8b18e2e179aabe446817cde94069a7`.
- Both overclocks request 1.25 V core voltage.

## Build the 350 MHz image

Use Arm GNU 14.2.Rel1, CMake, Ninja, Git and Python 3. From the repository root in a shell with arm-none-eabi-gcc on PATH:

```sh
mkdir -p build-source deps
tar -xJf source/picogus-pico2-350MHz-source.tar.xz -C build-source
git clone --branch 2.3.1 --depth 1 --recurse-submodules https://github.com/raspberrypi/pico-sdk.git deps/pico-sdk
git clone --branch sdk-2.3.1 --depth 1 --recurse-submodules https://github.com/raspberrypi/pico-extras.git deps/pico-extras
export PICO_SDK_PATH="$PWD/deps/pico-sdk"
export PICO_EXTRAS_PATH="$PWD/deps/pico-extras"
python3 -m venv .venv
. .venv/bin/activate
python -m pip install sympy scipy more-itertools
cmake -S build-source/sw -B build -G Ninja -DPICO_BOARD=pico2 -DPROJECT_TYPE=MULTIFW -DPICOGUS_CLOCK_KHZ=350000 -DPICOGUS_ALLOW_RP2350_OVERCLOCK=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build --target picogus --parallel
```

Output: `build/picogus.uf2`. For flashing, hold BOOTSEL while connecting the Pico 2 by USB, then copy the Pico 2 UF2 to its boot volume. For the DOS utility, follow the included pgusinit/README.md and Makefile.

## Build the 360 MHz image

Use the toolchain, SDK, Extras and Python environment from the 350 MHz instructions. From the repository root, extract a fresh copy of the source and apply the clock patch.

```sh
mkdir -p build-source-360
tar -xJf source/picogus-pico2-350MHz-source.tar.xz -C build-source-360
patch -d build-source-360 -p1 < source/picogus-pico2-360MHz.patch
cmake -S build-source-360/sw -B build-360 -G Ninja -DPICO_BOARD=pico2 -DPROJECT_TYPE=MULTIFW -DPICOGUS_CLOCK_KHZ=360000 -DPICOGUS_ALLOW_RP2350_OVERCLOCK=ON -DCMAKE_BUILD_TYPE=Release
SOURCE_DATE_EPOCH=1796658120 cmake --build build-360 --target picogus --parallel
sha256sum build-360/picogus.uf2
```

The patch only changes `sw/system/overclock.h`. The 360 MHz build uses a 1080 MHz PLL VCO with output dividers 3 and 1. The timer code is identical to the 350 MHz source.

The verification build produced all six modes and confirmed the PLL configuration in the compiled mode images. The UF2 was identified as a Pico 2 RP2350 ARM Secure image. With the original build date set via `SOURCE_DATE_EPOCH`, the build reproduced the previously saved UF2 byte for byte.

## Credits and licenses

[Full upstream project credits and license statement](https://github.com/polpo/picogus/tree/v4.2.0#open-source-credits). Upstream describes the software collection as GPL version 2. See [COPYING](COPYING) and the original file headers and component licenses in the source archive. Upstream hardware has separate license terms.

Firmware dependencies in the archived source:
- [polpo/rp2040-psram at 97e7539](https://github.com/polpo/rp2040-psram/tree/97e7539c8145c9e61186874b254ef6c349ecaeae)
- [wbcbz7/TinyUSB at 4a008bd](https://github.com/wbcbz7/tinyusb/tree/4a008bd5df1bbc2e0fa8269e6504f65fa6908853), based on [TinyUSB](https://github.com/hathach/tinyusb)
- [Ryzee119/tusb_xinput at 0f9cbc3](https://github.com/Ryzee119/tusb_xinput/tree/0f9cbc3953431c602376d7e7f3c7a6ff2149c544)
- [Raspberry Pi Pico SDK](https://github.com/raspberrypi/pico-sdk) and [pico-extras](https://github.com/raspberrypi/pico-extras)

Additional credits from the upstream README follow.


* [Raspberry Pi Pico C/C++ SDK](https://github.com/raspberrypi/pico-sdk)
* `pico_audio_i2s` from [pico-extras](https://github.com/raspberrypi/pico-extras)
* `stdio_async_uart` from [PicoCart64](https://github.com/kbeckmann/PicoCart64)
* `gus-x.cpp` adapted from [DOSBox-X](https://github.com/joncampbell123/dosbox-x)
* OPL/AdLib emulation from [rp2040-doom](https://github.com/kilograham/rp2040-doom) (based on [emu8950](https://github.com/digital-sound-antiques/emu8950))
* MPU-401 emulation adapted from [HardMPU](https://github.com/ab0tj/HardMPU) and [DOSBox-X](https://github.com/joncampbell123/dosbox-x)
* Tandy 3-voice emulation based on code contributed by [Aaron Giles](https://aarongiles.com/), adapted from [DREAMM](https://aarongiles.com/dreamm/) 
* CMS emulation based on code contributed by [Aaron Giles](https://aarongiles.com/), adapted from [DREAMM](https://aarongiles.com/dreamm/)
* USB support uses [TinyUSB](https://github.com/hathach/tinyusb) and [tusb_xinput](https://github.com/Ryzee119/tusb_xinput) with USB mass storage improvements by rppicomidi and wbcbz7.
* FAT drive support by [FatFS](https://elm-chan.org/fsw/ff/)

