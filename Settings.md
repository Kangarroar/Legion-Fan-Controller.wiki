## General

### Start Minimized to Tray
Launches the application directly to the system tray instead of opening the main window.

### Allow Window Resizing
Enables manual resizing of the main application window.

## System Tray

### Run at Windows Startup
Adds or removes the application from Windows startup.

When enabled, the application will automatically launch on system boot.
When disabled, it must be started manually.

Changes take effect on the next system startup.

---

## Fan Curve

### Lock Fan Curve Points
Prevents modification of the number of fan curve points, you can disable it. 
Max points available are 8, otherwise EC BSOD.

### Unlock Max RPM
Removes the default RPM cap and allows setting higher fan speeds (up to EC-supported limits).  
Use with caution as excessive values may increase wear and noise.

---

## Safety

### Enable Safeguards
- Prevents RPM lower than 2000 on >80°C or Last Point.

---

## Temperature Control

### Temperature Hysteresis Ramp Down Offset (°C)
Defines how many degrees below the ramp-up threshold the fan must cool before stepping down.
Example:
```
Point:   60°C
Offset:    3°C
RampDown: 57°C

Higher values reduce fan oscillation but delay spin-down.  
Lower values allow quicker deceleration but may cause frequent ramping.
```