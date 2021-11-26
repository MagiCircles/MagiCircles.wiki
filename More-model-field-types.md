*← Previous: [[Store JSON]]*

# ColorField

![Example ColorField](https://i.imgur.com/2fcId7e.png)

`${PROJECT}/models.py`:
```python
from magi.utils import ColorField

class Idol(MagiModel):
    color = ColorField(_('Color'), null=True)
    ...
```

# YouTubeVideoField

![](https://i.imgur.com/ipYPId7.png)

`${PROJECT}/models.py`:
```python
from magi.utils import YouTubeVideoField

class Idol(MagiModel):
    introduction_video = YouTubeVideoField(_('Introduction'), null=True)
    ...
```

It's also possible to provide different videos depending on the language the current user speaks:

```python
from magi.item_model import ALL_ALT_LANGUAGES
from magi.utils import YouTubeVideoField, YouTubeVideoTranslationsField

class Idol(MagiModel):
    introduction_video = YouTubeVideoField(_('Introduction'), null=True)
    INTRODUCTION_VIDEOS_CHOICES = ALL_ALT_LANGUAGES
    d_introduction_videos = YouTubeVideoTranslationsField(_('Introduction'), null=True)
```

It also needs to be added to `translated_fields` in your collection, see [[Translate fields values in multiple languages]].

#### Class methods

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| `parse_url` | Takes a URL and returns a dict code and start_time (if any) | url | dict |
| `url_from_code` | Returns a full URL from a code | code, start_time=None | string |
| `embed_url_from_code` | Returns the URL used to embed a video within an HTML page, used by item view when displaying the video | code, start_time=None | string |
| `embed_url` | Same but from a full URL instead of code | url | string |

```python
print YouTubeVideoField.parse_url('https://www.youtube.com/watch?v=bb1g60KgLpQ')
# { 'code': 'bb1g60KgLpQ' }
print YouTubeVideoField.embed_url('https://www.youtube.com/watch?v=bb1g60KgLpQ&t=200')
# 'https://www.youtube.com/embed/bb1g60KgLpQ?start=200'
```

# → Next: [[Transform images before saving them]]