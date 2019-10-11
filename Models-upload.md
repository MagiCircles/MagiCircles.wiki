*↑ Parent: [[MagiModel utils]]*

```python
from magi.utils import uploadToRandom, uploadItem

class Idol(MagiModel):
    image = models.ImageField(upload_to=uploadItem('idol'))
    other_image = models.ImageField(upload_to=uploadToRandom('idol'))
```

- `uploadItem` will use the `__unicode__` function of the model to name the file, in addition to random characters (to make sure browsers load the latest uploaded images when re-written). It is useful for SEO purposes and recommended for the main collections (cards, characters, ...).
- `uploadRandom` will just generate a random string as the file name. It's only recommended when the `__unicode__` of the model is meaningless or for user-submitted content (activities for example).

The parameter is the folder in which the image will be uploaded. It should preferably be a full, human readable word, for SEO purpose.

The folder can contain but should never end with a `/`.

# → Next: [[MagiModel images]]