*↑ Parent: [[Python utils]]*

*← Previous: [[Access MagiCollections]]*

If you use the recommended MagiForm classes, you don't need to worry about optimizing images yourself. Outside of this context, you may use `shrinkImageFromData`:

```python
from magi.utils import shrinkImageFromData

f = open('/tmp/image.png', 'r+')
image = shrinkImageFromData(f.read(), 'image.png')
```

You may also provide some settings:

```python
image = shrinkImageFromData(f.read(), 'image.png', settings={
    'resize': 'cover',
    'width': 200,
    'height': 200,
})
```

Settings can be either:
- `{ 'resize': 'cover' }`, with default values `{ 'width': 300, 'height': 300 }`
- `{ 'resize': 'fit' }`, with default values `{ 'max_width': MAX_WIDTH, 'max_height': MAX_HEIGHT, 'min_width': MIN_WIDTH, 'min_height': MIN_HEIGHT }` (default values in your django settings)

See [TinyPNG's documentation](https://tinypng.com/developers/reference) for more details about how images get resized.

# → Next: [[Validators]]