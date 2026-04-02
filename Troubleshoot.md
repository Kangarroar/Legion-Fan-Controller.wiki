## Fan curves are not being applied

### DEPRECATED
### 1. Check for `WinRing0.dll`
Make sure `WinRing0.dll` is located inside the `FanControl/` folder.

If it is missing, download it again from:

https://github.com/Kangarroar/Legion-Fan-Controller/raw/b3faf0e856f5ca9c3dd9ca2829f4f225a6a75e73/Lenovo%20Fan%20Controller/Fan%20Control/WinRing0x64.dll


Extract the archive and place `WinRing0.dll` back into the `FanControl/` directory.

---

### 2. Check Windows Defender

If `WinRing0.dll` exists but the program still does not apply fan curves:

- Open **Windows Security**
- Go to **Virus & threat protection**
- Open **Protection history**
- Check if `WinRing0.dll` was quarantined or removed

If it was quarantined:
- Restore the file
- Allow it on the device

---

### 3. Add Defender exclusion

After restoring the file:

- Run `AddDefenderExclusion.bat` as **Administrator**

This prevents Windows Defender from removing `WinRing0.dll` again.
