# Things I Learned Writing Emulators

Hey there! This is where I collect the notes, gotchas and game fixes that come up while I'm writing my emulators!! Some pages are quite detailed and describe the hardware and firmware, whereas others only explain why a specific game was broken and how to fix it. If you're writing an emulator yourself, this might save you some time :)

If you're looking for longer writeups, take a look at my blog at [layle.me](https://layle.me).

## GameCube & Wii

- [GX](<GameCube & Wii/GX.md>): Vertex skip, z-freeze and TEV wrapping
- [Memory](<GameCube & Wii/Memory.md>): Write-gather pipe (WPAR), ARAM DMA and uncached byte stores
- [Games](<GameCube & Wii/Games.md>): Game-specific bugs and fixes
- [Wiimmfi](<GameCube & Wii/Wiimmfi.md>): Name resolution, login, friends and matchmaking traffic
- [Starlet](<GameCube & Wii/Starlet/index.md>): Memory map, registers, interrupts and the boot chain from boot0 to boot2
- [IOS](<GameCube & Wii/Starlet/ios/index.md>): Kernel services, syscalls, IPC and the individual modules
- [NAND](<GameCube & Wii/Starlet/nand.md>): Page layout, reads, erases and programming
- [BootMii](<GameCube & Wii/Starlet/bootmii.md>): SD card startup, PPC payload and launching titles

## Game Boy Advance (GBA)

- [PPU](GBA/PPU.md): Bitmaps, tiles, sprites, windows, blending and affine layers

## PlayStation (PSX)

- [BIOS](PSX/BIOS.md): Boot behavior and getting to the BIOS shell
- [GPU](PSX/GPU.md): Rendering issues and GPU command handling
- [Games](PSX/Games.md): Game-specific bugs and fixes

## PlayStation Portable (PSP)

- [Overview](PSP/index.md): Byte order and virtual address space
- [Audio](PSP/Audio.md): Output channels, sample format, volume and buffer playback
- [Controller](PSP/Controller.md): Button bitfield and analog stick input
- [Display](PSP/Display.md): Screen resolution, vertical sync timing and framebuffer layout
- [Executables](PSP/Executables.md): PBP packages, PARAM.SFO, UMD disc images, ELF executables, PRX relocations and imports
- [Graphics Engine](PSP/GE.md): Display lists, color formats, vertices, textures, CLUT, blending and the alpha, depth and stencil tests
- [Library Functions](PSP/Libraries.md): Imported firmware functions with their NIDs, arguments and results
- [Threads](PSP/Threads.md): Thread states, scheduling, stacks and the per-thread area
- [VFPU](PSP/VFPU.md): Vector coprocessor prefixes and instruction support
