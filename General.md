# General

## Fan Curve

The fan curve is a 2D graph:

- **X Axis** → Temperature (°C)  
- **Y Axis** → Fan Speed (RPM, 0–5000)

Each point represents a temperature threshold and the RPM the fans will target when that threshold is reached.
<img width="928" height="509" alt="image" src="https://github.com/user-attachments/assets/1fec6817-6d00-43f7-8c2d-78135a5234b7" />


### Default Behavior

- Default number of points: **5**
- Moving a point changes both:
  - Temperature (X axis)
  - RPM (Y axis)
- You can click a point to manually enter exact Temperature and RPM values.

### CPU / GPU Behavior

- The **GPU curve mirrors the CPU curve RPM values**.
- You can adjust temperature thresholds independently by dragging points horizontally (X axis).
- RPM values are shared across fans.

---

## Advanced Settings

Click the **Advanced Settings** button to access:

- **Add Point**  
- **Remove Point**  
  - These options require enabling *"Unlock fan curve points"* in Settings.
- **Acceleration Value**
- **Deceleration Value**

Acceleration and Deceleration control how quickly the fan transitions between curve points.

---

## Reload Service

Top-left corner contains a **Reload icon**.

Clicking it reloads the background service.
