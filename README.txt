IVY LIGHT
=========

Version 4.2.0

New in 4.2: the Equalizer and the preset Sound Mountains can take the colors
of your screen. The light moves with the music, the main monitor colors it.

New in 4.1: IVY Touch, your Android phone in a window on the PC, over Wi-Fi.
It uses scrcpy, which it gets from its makers on your click.

New in 4.0: a new window with 34 themes, zoom, search, and parts you can pull
to the size you like.

New in 3.6: IVY Gear, the mouse can take the colors of the light strip.

New in 3.5: IVY Halo, the LED strip in the room, from the PC (Bluetooth).

New in 3.3: Spin, one light in your color going round and round.

The whole IVY Toolbox is included, so this version also has IVY Glow (the
RGB lights inside the PC) and the Sync Presets tab.


WHAT IT IS
----------

Light modes for the LED strip behind the main monitor. It replaces
SyncLight and has modes the original does not have:

  Screen      Screen Sync, Cinema, Color Mood, Impact, Screen + Bass
  Music       Equalizer, Sound Towers, Shockwave, Melody, Bass Fire...
  Scenes      Ivy & Butterflies, Aurora, Fireplace, Ocean, Rain, Galaxy...
  Motion      Rainbow, Comets, Scanner, Fireworks, Snake, Plasma...
  Useful      PC Load & Heat, CPU Temperature, Focus Timer, Daylight...
  My Colors   One Color, Two-Color Drift, Gradient, Paint

IVY Light is a part of IVY Toolbox. The apps are one program with one
home screen. This project has the whole program, so it can be built and
installed on its own.


WHAT YOU NEED FIRST
-------------------

  - Windows 11 (that is what it was made and tested on)
  - the 71-lamp Robobloq strip that came with SyncLight
    (USB 1A86:FE07)


HOW TO INSTALL
--------------

  1. On GitHub, open this project, click "Releases" on the right and
     download the .zip file of the newest version.
  2. Unzip it into a folder where it can stay, for example
     Documents\IVY Toolbox. Keep all the files together.
  3. Open "IVY Toolbox.exe". Windows may warn about an unknown program,
     because it is home-made and not signed.
  4. Close SyncLight. Only one program can use the strip. Then
     pick IVY Light on the home screen.

Your settings are kept in the folder app\data (in the zip: data), next to
the program.


HOW TO USE IT
-------------

  Pick a mode. Each one has its own sliders and colors.
  CPU Temperature asks once for administrator rights, because Windows only
  gives that number to administrators.


UPDATE
------

Close the program (right-click its icon next to the clock, then quit).
Copy the new files over the old ones, but keep your "data" folder.


REMOVE
------

Switch off "start with Windows" in the program, close it and delete its
folder. If you let it read the CPU temperature, press "Stop reading the
temperature" in the program first: that removes the helper.


WHAT IS IN THIS PROJECT
-----------------------

  The files that belong to IVY Light itself:
    src\modes.rs                  every light mode
    src\strip.rs, src\hid.rs      talk to the strip
    src\layout.rs, src\output.rs  where the lamps are, colors
    src\audio.rs, src\capture.rs  sound and screen
    src\heat.rs, src\gpu.rs       temperatures and load
  The rest is shared by all the apps. TECHNICAL.md has the details.

  To build it yourself: install Rust (https://rustup.rs), then run
      cargo build --release --bin ivy_light --bin ivy_heat --bin ivy_ram
  and copy target\release\ivy_light.exe to app\IVY Toolbox.exe and
  target\release\ivy_heat.exe to app\IVY Light Temperature.exe and
  target\release\ivy_ram.exe to app\IVY Glow Memory.exe.
