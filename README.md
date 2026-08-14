# stm32f746-vnc-web-ftp

VNC, web server and FTP running together on an STM32F746 Discovery, built on
SEGGER's evaluation software.

The board serves web pages, accepts FTP connections against emFile, and exports
its display over VNC so the UI can be driven from a PC.

## Licence, read this first

Everything under `OS/`, `IP/`, `FS/`, `GUI/`, `SSL/`, `SSH/`, `SECURE/`,
`CRYPTO/`, `USB-D/`, `USB-H/`, `COMPRESS/`, `MB/` and `SEGGER/` is SEGGER
**trial** software, not a bought licence. `License.txt` has the terms and
`AN00020_GettingStartedWithSeggerEvalsoftware.pdf` explains the evaluation
setup. Do not lift code out of here into anything shipped without settling
what SEGGER is owed.

## Layout

    Application/          Main.c and the per-stack demo tasks
    OS/ SEGGER/           embOS kernel, RTT, SystemView
    IP/                   emNet, including the web and FTP servers
    SSL/ SSH/ SECURE/ CRYPTO/   TLS, SSH, signature checking, crypto
    FS/                   emFile, the storage behind FTP
    GUI/                  emWin, drives the display and serves VNC
    Windows/              Visual Studio simulator, runs the UI on a PC
    USB-D/ USB-H/         USB device and host
    COMPRESS/ MB/ LIB/    emCompress, Modbus, prebuilt MIDI library
    IOT/                  IoT client
    BSP/ST/...            board setup and the BSP project
    Prebuild/             ready-made image, flash this to check the board
    Start.emProject       SEGGER Embedded Studio project
    Doc/                  SEGGER manuals

## Building

Open `Start.emProject` in SEGGER Embedded Studio, build, flash over the on-board
ST-LINK.

To check the board before building anything, flash
`Prebuild/STM32F746_ST_STM32F746G_DISCO.bin` using `Prebuild/CommandFile.jlink`.

The UI can be worked on without hardware. `Windows/GUI` has a Visual Studio
simulator that runs the same emWin code on a PC, and the solution for it sits
next to the BSP under `BSP/ST/STM32F746_STM32F746G_Discovery/`.

## Connecting

The board prints its address on RTT. From there:

- web server on port 80
- FTP on port 21, served out of emFile
- VNC on the emWin VNC port, connect with any VNC client to see the display

## About the build output

`BSP/ST/STM32F746_STM32F746G_Discovery/Output/` held 544 files: 270 object
files, their dependency files, the elf, the map and the generated linker script.
That was most of the 338 MB this repository weighed.

It is removed on this branch, in a commit of its own, and `.gitignore` keeps it
out now. Nothing about the build changes, it is all regenerated. The commit
before the removal still has it, and so does the `legacy/pre-rework` tag.
