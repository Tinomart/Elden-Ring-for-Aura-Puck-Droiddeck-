# Elden Ring on DroidDeck – setup guide

Requirements: DroidDeck, Elden Ring installed through Steam in DroidDeck, game version 1.17.3. Offline play only.

Run all commands in **DroidDeck's own terminal** (prompt `root@DroidDeck`), not in Termux.

## 1. Hide Easy Anti-Cheat and add steam_appid.txt

```bash
L=/data/data/com.droiddeck.launcher/files/linuxfs; G=$(find -L "$L/root/.local/share/Steam" -type f -name eldenring.exe 2>/dev/null | head -1); G=${G%/*}; echo "GAME: $G"; mv "$G/EasyAntiCheat/settings.json" "$G/EasyAntiCheat/settings.json.bak"; echo 1245620 > "$G/steam_appid.txt" && echo DONE
```

## 2. Set the launch option

Steam → Elden Ring → Properties → General → Launch Options:

```
bash -c 'exec "${@/start_protected_game.exe/eldenring.exe}"' -- %command%
```

## 3. Set the compatibility tool

Steam → Elden Ring → Properties → Compatibility → **Proton Experimental (Arm64)**

## 4. Install the GPU driver

Download the **Banners-Turnip A8xx Linux runtime ZIP** (`Turnip-v27.0.0-…-A8xx-Linux.zip`) from The412Banner/Banners-Turnip on GitHub and select it as the driver in DroidDeck.

## 5. Set the FEX preset

DroidDeck → Games → Elden Ring → game settings → FEX preset: **Stock FEX**

## 6. Turn off core pacing

DroidDeck settings → **Save power in steady games**: off

## 7. Install the regulation.bin

Download: https://github.com/Tinomart/Elden-Ring-for-Aura-Puck-Droiddeck-/releases/latest/download/regulation_droiddeck_1.17.3.bin

Download the file to the device's Downloads folder, then run:

```bash
L=/data/data/com.droiddeck.launcher/files/linuxfs; G=$(find -L "$L/root/.local/share/Steam" -type f -name eldenring.exe 2>/dev/null | head -1); G=${G%/*}; [ -f "$G/regulation.bin.orig" ] || cp "$G/regulation.bin" "$G/regulation.bin.orig"; F=$(ls -t /sdcard/Download/regulation_droiddeck*.bin | head -1); cp "$F" "$G/regulation.bin" && echo "INSTALLED: $F"
```

## 8. Launch the game

## Restore the original regulation.bin

```bash
L=/data/data/com.droiddeck.launcher/files/linuxfs; G=$(find -L "$L/root/.local/share/Steam" -type f -name eldenring.exe 2>/dev/null | head -1); G=${G%/*}; cp "$G/regulation.bin.orig" "$G/regulation.bin" && echo "ORIGINAL RESTORED"
```

## Notes

- A Steam update or file verification restores the EAC file and the original regulation.bin. Repeat steps 1 and 7 after that.
- The regulation.bin only works with game version 1.17.3.
- Do not play online with this setup.
