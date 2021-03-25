# Problems with `module-switch-on-connect`
## What does it do?
> Whenever a new sink or source appears, this module will switch the default sink/source to be the new sink/source

You can read more about it in the [freedesktop.org specification](https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/Modules/#module-switch-on-connect)

## Why is this a problem for Soundux
We load a `module-null-sink` which would be automatically set as default sink by this module.  
This results in you not being able to hear anything.

## How to permanently disable it
* Open `/etc/pulse/default.pa` with your favorite text editor with root privileges. (e.g. `sudo nano /etc/pulse/default.pa`)
  * On some distributions it is located under `/usr/share/pulseaudio/default.pa` instead
* Comment out the line `load-module module-switch-on-connect` (put a `#` in front of the line)
* The module will no longer be loaded at boot