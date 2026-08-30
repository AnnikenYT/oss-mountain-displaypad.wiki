Welcome to the Wiki!

## Packages

This Repository contains two packages:
`displaypad-driver` ("driver") and `displaypad-lib` ("lib"/"library").

The **driver** contains low-level communication with the board, and is really not meant to be used on its own.

The **library** is a user-friendly way to interact with the hardware. This is what you should be using. As such, **this documentation only covers using the library**.

If you do need to use the driver, check out [examples/driver_example.py](https://github.com/AnnikenYT/oss-mountain-displaypad/blob/main/examples/driver_example.py) and [packages/driver/README.md](https://github.com/AnnikenYT/oss-mountain-displaypad/blob/main/packages/driver/README.md). Other than that, little documentation is available.

## Getting Started
- Install the library from [PyPi](https://pypi.org/project/displaypad-lib/): `pip install displaypad-lib`.
- Verify hardware access if needed (e.g., udev rules); see project README for platform notes.
- Create a minimal app:
```python
from displaypad_lib import DisplayPad, Key

class Hello(Key):
    def render(self, ctx):
        ctx.fill("black")
        ctx.center_text("Hello", color="white")

pad = DisplayPad()
pad[0] = Hello()

try:
    while True:
        pad.update(100)
except KeyboardInterrupt:
    pass
finally:
    pad.disable()
```
- Look at [examples/clock.py](https://github.com/AnnikenYT/oss-mountain-displaypad/blob/main/examples/clock.py) and [examples/lib_example.py](https://github.com/AnnikenYT/oss-mountain-displaypad/blob/main/examples/lib_example.py) for richer patterns (fonts, graphs, icons).

## Connection & Hotplugging
- **Default Behavior**: `DisplayPad()` defaults to `auto_connect=True`, which connects hardware on startup. If device is absent, it raises `DeviceNotFoundError`.
- **Non-blocking / Hotplugging**: Pass `auto_connect=False` to initialize in a disconnected state without raising exceptions if hardware is absent.
- **Monitoring**: Use `displaypad_driver.hotplug.USBHotplugMonitor` to poll for USB `add`/`remove` events and `pad.try_connect()` to handle device connection dynamically.