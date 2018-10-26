*↑ Parent: [[Advanced tutorials]]*

*← Previous: [[Custom users preferences and settings]]*

If the license offers a set of nice illustrations, you may want to use them to help the website look good.

Example of illustrations that can be used:

![Example of illustrations that can be used](https://i.imgur.com/X3QoKnL.png)

# Homepage

## Background

![Example of homepage with background](https://i.imgur.com/TcJW9yH.png)

It's recommended to use a simple, light colored patterned background.

Takes a full URL or a path in `static/img/`.

`${PROJECT}/settings.py`:
```python
HOMEPAGE_BACKGROUND = 'bg_pattern.png'
```

## Art

![Examples of homepage with art background, centered](https://i.imgur.com/0abjftU.png)
![Examples of homepage with art background with characters](https://i.imgur.com/iBy6mZg.png)
![Examples of homepage with art background on the side](https://i.imgur.com/fcSFfj5.png)

`HOMEPAGE_ARTS` in your [[Website settings]] takes a list of dictionaries with:
- `url` (required): URL of the image (full URL or a path in `static/img/`).
- `hd_url` (optional): You may provide a small, mobile-optimized image in `url` and the full size image in `hd_url` (full URL or a path in `static/img/`). It will be loaded dynamically with Javascript if the screen is considered big enough.
- `about_url` (optional): If provided, a ℹ️ icon will be displayed on the bottom left corner to allow users to learn more about the background.

`${PROJECT}/settings.py`:
```python
HOMEPAGE_ARTS = [
    {
	'url': u'background_1.png',
    },
    {
        'url': u'background_2.png',
    },
]
```

A random value within the list will be used every time the homepage is loaded.

Staff members are allowed to test backgrounds using the `GET` parameter preview which takes the full URL of an image.

***

If your background is not positioned correctly, you can configure `HOMEPAGE_ART_POSITION`:

`${PROJECT}/settings.py`:
```python
HOMEPAGE_ART_POSITION = {
    'position': 'center right',
    'size': 150,
    'y': 40,
    'x': 100,
}
```

![Before/After repositioning homepage art](https://i.imgur.com/TprRfVr.png)

***

If you would like to use illustrations from items in database, you can add the list of arts in your [[generated settings|Use generated settings]]:

`${PROJECT}/management/commands/generate_settings.py`:
```python
homepage_arts = [
    {
        'url': card.art_url,
        'hd_url': card.art_2x_url or card.art_original_url,
        'about_url': card.item_url,
    }
    for card in models.Card.objects.filter(show_art_on_homepage=True, art__isnull=False).exclude(art='')
]
...
generateSettings({
    ...
    'HOMEPAGE_ARTS': homepage_arts,
})
```

`${PROJECT}/settings.py`:
```python
from django.conf import settings as django_settings

HOMEPAGE_ARTS = getattr(django_settings, 'HOMEPAGE_ARTS', None)
```

***

If you have illustrations per character and want to give your users a personalized experience, you can provide `RANDOM_ART_FOR_CHARACTER`. It will only be called when the user is logged in, has at least one favorite character set up in their settings, with a 20% chance (the remaining 80% of the time, a random choice from the provided `HOMEPAGE_ARTS` will be returned).

`${PROJECT}/utils.py`:
```python
def randomArtForCharacter(character_id):
    try:
        card = models.Card.objects.filter(
            show_art_on_homepage=True,
            character_id=character_id,
        ).order_by('?')[0]
    except IndexError:
        return {
            'url': 'default_art.png',
        }
    return {
        'url': card.art_url,
        'hd_url': card.art_2x_url or card.art_original_url,
        'about_url': card.item_url,
    }
```

`${PROJECT}/settings.py`:
```python
from .utils import randomArtForCharacter

RANDOM_ART_FOR_CHARACTER = randomArtForCharacter
```

# ℹ︎ See also: [[Activities tabs]]
# ℹ︎ See also: [[Disable activities]]

# Profiles

## Backgrounds

TBD

## Account headers

TBD

# → Next: [[More]]
