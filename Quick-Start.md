## Getting Started
- Install the library (and driver) from the repo root: `pip install -e packages/library -e packages/driver`.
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
- Look at `examples/clock.py` and `examples/lib_example.py` for richer patterns (fonts, graphs, icons).