*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Models upload]]*

If your model contains images, you may access the following properties for each of the images, where `image` is the name of the field:

| Key | Value | Example |
|-----|-------|---------|
| `image_url` | The full url of the `image` field | `//i.sample.com/static/uploaded/idols/Nozomi.png` |
| `http_image_url` | The full url of the `image` field with `http` (when `//` URLs are not supported, such as in emails or when sharing) | `http://i.sample.com/static/uploaded/idols/Nozomi.png` |

For example, this model contains 2 image fields: `image` and `art`.

`${PROJECT}/models.py`:
```python
from magi.item_model import MagiModel

class Card(MagiModel):
    ...
    image = models.ImageField(_('Icon'), upload_to=uploadItem('card'), null=True)
    art = models.ImageField(_('Art'), upload_to=uploadItem('card/art'), null=True)
```

The following properties are available:

```python
card = models.Card.objects.get(id=1)

card.image_url # '//i.your.domain/u/card/501Kasumi-aSHaFE.png'

card.http_image_url # 'https://i.your.domain/u/card/501Kasumi-aSHaFE.png'
```

# → Next: [[BaseAccount model]]