# KeyContext

`displaypad_lib.keycontext.KeyContext` is the drawing context for a single key on the DisplayPad. It operates on an isolated per-key `PIL.Image` canvas and provides direct access to native PIL `ImageDraw` (`ctx.draw`), automatically scoping drawing to the key's surface with automatic clipping.

## Dimensions & Isolated Surface
- Per-key size: `width` and `height` (e.g., 102×102).
- Top-left corner `(0, 0)` is natively the top-left of the key canvas for every key.
- Each key renders onto its own independent per-key `PIL.Image` canvas (`ctx.image`).
- `ctx.draw`: Native `PIL.ImageDraw.ImageDraw` instance for calling Pillow drawing methods directly.
- **Automatic Clipping**: Any drawing commands outside `(0, 0, width, height)` are clipped to the key surface, completely preventing drawing spill or bleed into neighboring keys.

## Font Management
- `get_default_font(size=18)`: Automatically loads a crisp, bold system font (`DejaVuSans-Bold`, `FreeSansBold`, `LiberationSans-Bold`, or scaled PIL font) at 18pt by default for high readability.
- `set_font(font)`: Changes the active font for this context.

## Drawing & Layout Helpers
- `draw`: Direct `PIL.ImageDraw.ImageDraw` instance for native Pillow drawing methods (`ctx.draw.rectangle`, `ctx.draw.rounded_rectangle`, `ctx.draw.polygon`, `ctx.draw.pieslice`, `ctx.draw.text`, etc.).
- `__getattr__` forwarding: Any standard PIL `ImageDraw` method called on `ctx` (e.g. `ctx.line(...)` or `ctx.chord(...)`) is forwarded directly to `ctx.draw`.
- `text(x, y, text, fill="white", font=None)`: Draw text at local coordinates. Accepts both `fill` and `color` parameter aliases.
- `rectangle(x, y, w, h, fill="red")`, `rounded_rectangle(x, y, w, h, radius=10, fill="red")`, `ellipse(x, y, w, h, fill="red")`, `line(x1, y1, x2, y2, fill="red", width=1)`, `polygon(points, fill="red")`, `arc(x1, y1, x2, y2, start, end, fill="red", width=1)`: Primitives using exact pixel bounding bounds with `color`/`fill` alias support.
- `center_text(text, y=None, fill="white", font=None)`: Centers text within key bounds using exact `textbbox` baseline offsets.
- `fill(fill="black")` / `clear()`: Fills the whole key area (clear is an alias for fill black).
- `paste_image(pil_image, x=0, y=0)`: Pastes a `PIL.Image` onto the key surface with alpha mask support.
- `apply_alpha_mask(alpha_mask)`: Applies an alpha mask to the key image surface.

## Example Reference
```python
# Inside Key.render(ctx):
ctx.fill("navy")
ctx.center_text("MEDIA", color="white")

# Native ImageDraw usage:
ctx.draw.rounded_rectangle([0, 0, ctx.width - 1, ctx.height - 1], radius=20, fill="darkred")
```