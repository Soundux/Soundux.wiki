# Debugging Soundux

When reporting bugs please make sure you start Soundux with the debug flag. Here is how you can do that

## Linux
### Any shell
```sh
SOUNDUX_DEBUG=1 soundux
```
If you are using the Flatpak version run this instead:
```sh
SOUNDUX_DEBUG=1 flatpak run io.github.Soundux
```

## Windows

### PowerShell
```ps1
$env:SOUNDUX_DEBUG = '1'
C:\Program Files (x86)\Soundux\soundux.exe
```

### CMD
```cmd
export SOUNDUX_DEBUG=1
C:\Program Files (x86)\Soundux\soundux.exe
```