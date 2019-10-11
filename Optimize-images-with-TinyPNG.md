*↑ Parent: [[Python utils]]*

*← Previous: [[Access MagiCollections]]*

# [[MagiModel]]

If you use [[MagiModel]] (or `BaseModel`), you can compress images 2 ways:

- **Asynchronously and by keeping the original image** (recommended):
    - ↳ See [[MagiModel images]]
- **On upload, and the original image is lost**:
    - ↳ See [[Transform images before saving them]]

In both cases, you can specify some compression settings in your model with the variable `tinypng_settings`.

Settings can be either:
- `{ 'resize': 'cover' }`, with default values `{ 'width': 300, 'height': 300 }`
- `{ 'resize': 'fit' }`, with default values `{ 'max_width': MAX_WIDTH, 'max_height': MAX_HEIGHT, 'min_width': MIN_WIDTH, 'min_height': MIN_HEIGHT }` (default values in your django settings)

See [TinyPNG's documentation](https://tinypng.com/developers/reference) for more details about how images get resized.

# Manual

It's not recommended, but if for some reason, you need to do compress images manually, you can use `shrinkImageFromData`:

```python
from magi.utils import shrinkImageFromData

f = open('/tmp/image.png', 'r+')
image = shrinkImageFromData(f.read(), 'image.png')
```

You can also provide some settings:

```python
image = shrinkImageFromData(f.read(), 'image.png', settings={
    'resize': 'cover',
    'width': 200,
    'height': 200,
})
```

# → Next: [[Validators]]