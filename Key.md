# Key

`displaypad_lib.Key` — base class for all keys on the pad.

## Creating a Key

Subclass `Key` and implement `render(ctx)`:

```python
from displaypad_lib import Key

class MyKey(Key):
    def render(self, ctx):
        ctx.fill("navy")
        ctx.center_text("Hi", color="white")
```

Assign it to a slot:

```python
pad[0] = MyKey()
```

## Lifecycle Hooks

Override any of these in your subclass:

| Hook | When it's called |
|:---|:---|
| `on_mount(index)` | When the key is assigned to a slot. `self.index` is set here |
| `on_press()` | Button pressed down |
| `on_release()` | Button released |
| `on_double_press()` | Two presses within `dc_window` (default 0.6 s) |
| `on_long_press()` | Button held for ≥ 0.8 s |
| `on_tick()` | Every `update()` call — use for animations and timers |

Call `self.request_redraw()` whenever your key's visual state changes. The next `update()` will call `render()` and upload the tile.

## Built-in Key Types

### `LabelKey`

Centered text with a solid background.

```python
LabelKey(label, bg_color="navy", text_color="white", font_size=18)
```

```python
pad[0] = LabelKey("Play", bg_color="green")
```

### `IconKey`

Static image, scaled to fit with a margin.

```python
IconKey(image_or_path, margin=10)
```

```python
pad[1] = IconKey("icons/play.png")
pad[2] = IconKey(pil_image, margin=5)
```

### `GifKey`

Animated GIF at the file's native per-frame timing.

```python
GifKey(gif_path_or_image, rotation=0)
```

```python
pad[3] = GifKey("anim.gif")
```

If the source is not animated, displays the first frame as a static image.

### `FramerateLimitedKey`

Base class for keys that should redraw at a capped frame rate.

```python
class ClockKey(FramerateLimitedKey):
    def __init__(self):
        super().__init__(fps=2)
    def render(self, ctx):
        ctx.fill("black")
        ctx.center_text(time.strftime("%H:%M"), color="white")
```

### `LoggerKey`

Diagnostic key — logs press/release to Python logger, renders a blue "LOG KEY N" tile.

```python
LoggerKey(idx=0)
```
