*↑ Parent: [[MagiModel utils]]*

# Field classes

The field class you'll use to save images is called **`ImageField`**.

To save any other type of file (not images), the field class is called **`FileField`**.

In both cases, you'll need to specify how you want your files to be uploaded. To do so, you have 2 options:

- `uploadItem` will use the `__unicode__` function of the model to name the file, in addition to random characters (to make sure browsers load the latest uploaded images when re-written). It is useful for SEO purposes and recommended for the main collections (cards, characters, ...).
- `uploadRandom` will just generate a random string as the file name. It's only recommended when the `__unicode__` of the model is meaningless or for user-submitted content (activities for example).

Both take as a parameter the folder in which the image will be uploaded. It should preferably be a full, human readable word, for SEO purpose. The folder can contain but should never end with a `/`.

`${PROJECT}/models.py`:
```python
from django.db import models
from magi.item_model import MagiModel
from magi.utils import uploadToRandom, uploadItem

class Card(MagiModel):
    ...
    image = models.ImageField(_('Image'), upload_to=uploadItem('card'), null=True)
    document = models.FileField(_('Document'), upload_to=uploadItem('card/document'), null=True)
```

- [Utils](#utils)
- [Process images](#process-images)
- [Multiple images fields](#multiple-images-fields)
- [Files: only allow some extensions](#files-only-allow-some-extensions)

## Utils

For all your images and files, you may access the following properties, where `{}` is the name of the field:

| Key | Value |
|-----|-------|
| `{}_url` | The full url of the image/file field |
| `http_{}_url` | The full url of the image/file field with `http` (when `//` URLs are not supported, such as in emails or when sharing) |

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

print card.image_url
# '//i.your.domain/u/card/501Kasumi-aSHaFE.png'

print card.http_image_url
# 'https://i.your.domain/u/card/501Kasumi-aSHaFE.png'

print card.art_url
# '//i.your.domain/u/card/art/501Kasumi-T93cfm.png'

print card.http_art_url
# 'https://i.your.domain/u/card/art/501Kasumi-T93cfm.png'
```

## Process images

By creating fields with a specific name, MagiCircles can automatically process images for you.

The processing is done asynchronously and through a queue to avoid slowing down the site if too many requests involving uploads are done at the same time.

### Compress with TinyPNG and keep the original

This is recommended for the main images of your main models.

The compressed images will be used in list view or at the top of the item details in the item view.

For other images in the main models that only show up in the list of details in the item view, it's recommended to use thumbnails instead (see below).

It's also recommended to resize the images in the list to the max width they can be displayed at, using `tinypng_settings` in your model (See [[Optimize or resize images]] for how to configure these settings).

Because each compressed image costs $0.009, and $0.018 when compressed + resized, it is not recommended to compress images that are created by users (activities, collectibles, etc) or not viewed often.

![pricing](https://i.imgur.com/MjdQdmD.png)

`${PROJECT}/models.py`:
```python
from magi.models import uploadItem, uploadTiny

class Card(MagiModel):
    ...
    art = models.ImageField(_('Art'), upload_to=uploadItem('card/art'), null=True)
    _original_art = models.ImageField(upload_to=uploadTiny('card/art'), null=True)

    # Optional
    tinypng_settings = {
        'art': {
            'resize': 'scale',
            'width': 320,
        }
    }
```

After being processed, `art` will contain the compressed image. In this example, it will also be resized.

You can still access the original image like this (whether or not it has been processed yet):

```python
print card.art_original
# <ImageFieldFile: u/c/art/501Kasumi-Toyama-Pure-Go-Ahead-ZyYtxU.png>

print card.art_original_url
# u'//i.bandori.party/u/c/art/501Kasumi-Toyama-Pure-Go-Ahead-ZyYtxU.png'

print card.http_art_original_url
# u'https://i.bandori.party/u/c/art/501Kasumi-Toyama-Pure-Go-Ahead-ZyYtxU.png'
```

Examples:

- [Original image](https://i.bandori.party/u/items/3k4wTVHappy-Gem-medium-musPsY.png) - [Compressed image](https://i.bandori.party/u/items/20Happy-Gem-medium-mUtj4o.png)

![](https://i.bandori.party/u/items/3k4wTVHappy-Gem-medium-musPsY.png)
![](https://i.bandori.party/u/items/20Happy-Gem-medium-mUtj4o.png)

- [Original image](https://i.bandori.party/u/c/art/501Kasumi-Toyama-Pure-Go-Ahead-ZyYtxU.png) - [Compressed + resized version](https://i.bandori.party/u/c/art/501Kasumi-Toyama-Pure-Go-Ahead-T93cfm.png)

![](https://i.bandori.party/u/c/art/501Kasumi-Toyama-Pure-Go-Ahead-ZyYtxU.png)
![](https://i.bandori.party/u/c/art/501Kasumi-Toyama-Pure-Go-Ahead-T93cfm.png)

### Thumbnails

#### Compressed thumbnails

This is recommended for all the images in the main items that are visited the most. It makes the pages load faster for people who may not have a fast connection.

It doesn't make sense to have both compressed thumbnails and compressed images (see above) if the images only show up at the top of the item or in the list, because the compressed image will always be used, and not the compressed thumbnail.

It's also recommended to resize images to the max width they can be displayed at, using `tinypng_settings` in your model (See [[Optimize or resize images]] for how to configure these settings).

`${PROJECT}/models.py`:
```python
from magi.models import uploadItem, uploadTthumb

class Card(MagiModel):
    art = models.ImageField(_('Art'), upload_to=uploadItem('card/art'), null=True)
    _tthumbnail_art = models.ImageField(upload_to=uploadTthumb('card/art'), null=True)
```

Example:

- [Original image](https://i.bandori.party/u/c/art/501Kasumi-Toyama-Pure-Go-Ahead-ZyYtxU.png) - [Compressed thumbnail](https://i.bandori.party/u/c/art/tthumb/501Kasumi-Toyama-Pure-Go-Ahead-6T1aCt.png)

![](https://i.bandori.party/u/c/art/501Kasumi-Toyama-Pure-Go-Ahead-ZyYtxU.png)
![](https://i.bandori.party/u/c/art/tthumb/501Kasumi-Toyama-Pure-Go-Ahead-6T1aCt.png)

#### Non-compressed thumbnails

This is recommended for user generated content, specifically collectibles, because users may upload very large images which can cost us + users a lot to lot in bandwidth when usually a simple thumbnail would be enough.

It's also recommended to resize images to the max width they can be displayed at, using `thumbnail_size` in your model (See [[Optimize or resize images]] for how to configure these settings).

Example: account screenshots, event ranking screenshots.

`${PROJECT}/models.py`:
```python
from magi.models import uploadItem, uploadThumb

class EventParticipation(MagiModel):
    screenshot = models.ImageField(_('Screenshot'), upload_to=uploadItem('event_screenshot'), null=True)
    _thumbnail_screenshot = models.ImageField(upload_to=uploadThumb('event_screenshot'), null=True)
```

Example:

- [Original image](https://i.bandori.party/u/event_screenshot/fgXrfXEvento-partecipato-6POaxI.PNG) - [Non-compressed thumbnail](https://i.bandori.party/u/event_screenshot/thumb/17585Searching-for-Stars-5eqt4H.PNG)

![](https://i.bandori.party/u/event_screenshot/fgXrfXEvento-partecipato-6POaxI.PNG)
![](https://i.bandori.party/u/event_screenshot/thumb/17585Searching-for-Stars-5eqt4H.PNG)

#### For both compressed and non-compressed thumbnails

The thumbnails are automatically used in the details of item views. When you click on the thumbnails, the original image can be downloaded.

You can access thumbnails like so:

```python
print card.art_thumbnail
# <ImageFieldFile: u/c/art/tthumb/501Kasumi-Toyama-Pure-Go-Ahead-6T1aCt.png>

print card.art_thumbnail_url
# u'//i.bandori.party/u/c/art/tthumb/501Kasumi-Toyama-Pure-Go-Ahead-6T1aCt.png'

print card.http_art_thumbnail_url
# u'https://i.bandori.party/u/c/art/tthumb/501Kasumi-Toyama-Pure-Go-Ahead-6T1aCt.png'
```

If the generated thumbnail doesn't look good, a custom thumbnail can be uploaded via the edit form. In that case, it will be resized and compressed for you, but it's your job to make it a square.

To be able to upload your own custom thumbnail, you need the permission `upload_custom_thumbnails`. By default, there are no group with this permission.

### 2x images

A 2x version of an image can be uploaded manually using [waifu2x](http://waifu2x.udp.jp/).

When it has been uploaded, users can download both the original and 2x images:

![](https://i.imgur.com/TUJZWXG.png)

To enable it, you need to add a field to the model:

`${PROJECT}/models.py`:
```python
from magi.models import uploadItem, upload2x

class Card(MagiModel):
    ...
    art = models.ImageField(_('Art'), upload_to=uploadItem('card/art'), null=True)
    _2x_art = models.ImageField(upload_to=upload2x('card/art'), null=True)
```

Only users with the permission `upload_custom_2x` can upload the 2x versions. By default, there are no group with this permission.

Note: It is planned to automate the generation of 2x images in the future versions of MagiCircles, just like thumbnails and compressed images.

## Multiple images fields

It's possible to save multiple images in a model without having a field for each image.

`${PROJECT}/models.py`:
```python
from magi.item_model import (
    MagiModel,
    UserImage,
)

class Idol(MagiModel):
    images = models.ManyToManyField(UserImage, related_name='idol_images', verbose_name=_('Photos'), null=True)
```

By default, multi images fields are limited to 10 images. This limit can be changed using `{FIELD_NAME}_MAX` in the model. To remove the limit completely (not recommended), set to `None`.

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    images = models.ManyToManyField(UserImage, related_name='idol_images', verbose_name=_('Photos'), null=True)
    IMAGES_MAX = 3
```

It's possible to select images for deletion when editing the item.

![](https://i.imgur.com/IIbew0V.png)

In the default Item view, they'll be displayed like so, with links to open them in a new window:

![](https://i.imgur.com/u9dnV66.png)

## Files: only allow some extensions

to do

# ℹ︎ See also: [[Optimize or resize images]]
# → Next: [[DateTime fields]]