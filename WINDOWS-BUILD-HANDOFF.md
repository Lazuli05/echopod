# Build the EchoPod firmware with all three fixes on Windows

Branch: `all-three-fixes` on https://github.com/Lazuli05/echopod
(faster music check + screen stays on while plugged in + vol+/vol− shuffle chord)

## 1. Install the tools (once)

1. Install MSYS2 from https://www.msys2.org.
2. Open the **MSYS2 CLANG64** shell from the Start menu and run:

   ```sh
   pacman -Syu
   pacman -S git mingw-w64-clang-x86_64-{clang,compiler-rt,cmake,ninja,SDL2} \
             mingw-w64-clang-x86_64-arm-none-eabi-{gcc,binutils,newlib}
   ```

3. Check the firmware compiler is there, and note the version for later:

   ```sh
   arm-none-eabi-gcc --version
   ```

## 2. Get the code

Still in the CLANG64 shell:

```sh
cd ~
git clone -b all-three-fixes https://github.com/Lazuli05/echopod
cd echopod
```

## 3. Build the firmware

```sh
CMAKE_GENERATOR=Ninja cmake --preset release
cmake --build --preset release
```

If it works, the firmware is `build/release/HIFIEC90.IMG`
(in Windows Explorer: `C:\msys64\home\<you>\echopod\build\release\HIFIEC90.IMG`).

## 4. If the build stops with "overflowed by N bytes"

This is likely. The player's code memory is almost full: with Arm GNU
Toolchain 15.3 (the one the README's Mac instructions install), unmodified
upstream has only 84 bytes of code space left, its rescan module is 124 bytes
over, and the three fixes add about 650 bytes. A different compiler version
moves those numbers.

Send Claude:
- the output of `arm-none-eabi-gcc --version`
- every line containing `overflowed by` or `will not fit`

Claude can then trim code so it fits. Don't install an image from a build
that failed: the build doesn't write one.

## 5. Install it on the player

Follow `docs/device-install.md` (Windows steps are there). In short, with
EchoPod already running on the player:

```powershell
Copy-Item build\release\HIFIEC90.IMG E:\
Get-FileHash E:\HIFIEC90.IMG
```

E: is the player's internal drive. Then eject, unplug and let it update.

## What to try once it's installed

- **Shuffle chord:** press vol+ and vol− together. Shuffle goes Off → Songs →
  Albums → Off. A message shows the mode while the screen is on.
- **Screen while plugged in:** on USB power the screen no longer times out.
  Power still turns it off.
- **Music check:** reconnecting the card or USB with nothing changed should
  finish noticeably faster, especially with every album as its own top-level
  folder.
