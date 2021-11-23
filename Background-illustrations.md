*↑ Parent: [[Advanced tutorials]]*

*← Previous: [[Custom users preferences and settings]]*

If the license offers a set of nice illustrations, you may want to use them to help the website look good.

Example of illustrations that can be used:

![Example of illustrations that can be used](https://i.imgur.com/X3QoKnL.png)

# Backgrounds

Plain backgrounds (without any character) can be used:
- [as profile backgrounds](#profiles)
- [as homepage backgrounds (when foreground is specified)](#art)

Set up backgrounds in settings, you can either use `BACKGROUNDS` or `GET_BACKGROUNDS`. See [[Website settings]].

![](https://i.idol.st/u/user_images/UuC7CnOPPK9V5sHDMEF00Q1hXJoGY5.png)

# Homepage

## Background

![Example of homepage with background](https://i.imgur.com/TcJW9yH.png)

It's recommended to use a simple, light colored patterned background.

Takes a full URL or a path in `static/img/`.

`${PROJECT}/settings.py`:
```python
HOMEPAGE_BACKGROUND = 'bg_pattern.png'
```

## Ribbon

![Example of homepage with ribbon](https://i.imgur.com/9AN4rvW.png)

If the text is hard to read because the background is too rich, you can add a flat ribbon:

`${PROJECT}/settings.py`:
```python
HOMEPAGE_RIBBON = True
```

## Art

![Examples of homepage with art background, centered](https://i.imgur.com/0abjftU.png)
![Examples of homepage with art background with characters](https://i.imgur.com/iBy6mZg.png)
![Examples of homepage with art background on the side](https://i.imgur.com/fcSFfj5.png)

`HOMEPAGE_ARTS` in your [[Website settings]] takes a list of dictionaries with:
- `url` (required): URL of the image (full URL or a path in `static/img/`).
- `hd_url` (optional): You may provide a small, mobile-optimized image in `url` and the full size image in `hd_url` (full URL or a path in `static/img/`). It will be loaded dynamically with Javascript if the screen is considered big enough.
- `about_url` (optional): If provided, a ℹ️ icon will be displayed on the bottom left corner to allow users to learn more about the background.
- `foreground_url`, `side`, `position`, `gradient` (all optional): See below.

`${PROJECT}/settings.py`:
```python
HOMEPAGE_ARTS = [
    {
	'url': u'background_1.png',
    },
    {
        'url': u'background_2.png',
    },
    ...
]
```

A random value within the list will be used every time the homepage is loaded.

Staff members are allowed to test backgrounds using the `GET` parameter `preview` which takes the full URL of an image.

***

![Examples of homepage with all 3 options for sides](https://i.imgur.com/W4QfhxK.png)

By default, the background will show across the whole page and the website's details will be centered.

If your background features character(s), you may want to have it on the side. Choices are: `left`, `right` or `across`.

`${PROJECT}/settings.py`:
```python
HOMEPAGE_ART_SIDE = 'left'
```

You can also specify `side` within each art dict in `HOMEPAGE_ARTS`.

If your character is centered on your image, you'll need to do some adjustments using `position` in `art` in `HOMEPAGE_ARTS` or globally with `HOMEPAGE_ART_POSITION`:

![Example of homepages with a character centered adjusted with position](https://i.imgur.com/1iQudfE.png)

***

![Background + Foreground used in example below](https://i.imgur.com/Xva3DZC.png)
![Example with foreground images](https://i.imgur.com/mc20W4H.png)

If your art `url`s don't have characters and you have transparent images of characters, you can specify `foreground_url` in your art dictionaries in `HOMEPAGE_ARTS`.

`${PROJECT}/settings.py`:
```python
HOMEPAGE_ARTS = [
    {
        'url': u'background_1.png',
	'foreground_url': u'honoka.png',
    },
    {
        'url': u'background_1.png',
	'foreground_url': u'kotori.png',
    },
    ...
]
```

If you have plain backgrounds (no characters) specified in `BACKGROUNDS` in your settings, `url` becomes optional and a random background will be picked when `url` is not specified:

`${PROJECT}/settings.py`:
```python
BACKGROUND = [
    {
        'id': 1,
        'image': u'background_1.png',
        'name': _('Rainbow'),
    },
    ...
]
HOMEPAGE_ARTS = [
    {
	'foreground_url': u'honoka.png',
    },
    {
	'foreground_url': u'kotori.png',
    },
    ...
]
```

Staff members are allowed to test foregrounds using the `GET` parameter `foreground_preview` which takes the full URL of an image. Both `preview` and `foreground_preview` can be combined.

***

![Before/After repositioning homepage art](https://i.imgur.com/y2dp2f4.png)

If your background is not positioned correctly, you can configure `HOMEPAGE_ART_POSITION`:

`${PROJECT}/settings.py`:
```python
HOMEPAGE_ART_POSITION = {
    'position': 'center right',
    'size': '150%',
    'y': '40%',
    'x': '100%',
}
```

Default values for each fields:

```python
DEFAULT_HOMEPAGE_ART_POSITION = {
    'position': 'center center',
    'size': 'cover',
    'y': 'center',
    'x': 'center',
}
```

You can also specify `position` within each art dict in `HOMEPAGE_ARTS`.

![Before/After repositioning homepage foreground](https://i.imgur.com/ZRG1F0s.png)

If you need to re-position the foreground, there are no settings available for that so you will need to write some LESS/CSS to achieve it:

`${PROJECT}/static/less/style.less`:
```css
.current-activity_list[class*="shortcut-"], .current-index {
    .home-wrapper {
        .home-foreground img {
            width: 50%;
            top: 55%;
        }
        &.right .home-foreground img {
            left: 45%;
    	}
        &.left .home-foreground img {
            left: -5%;
        }
    }
}
```

***

![](https://i.imgur.com/BwJZxEF.png)

If the text is hard to read because the background is too rich, you can add a white gradient halo:

`${PROJECT}/settings.py`:
```python
HOMEPAGE_ART_GRADIENT = True
```

You can also specify `gradient` within each art dict in `HOMEPAGE_ARTS`.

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
