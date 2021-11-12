*↑ Parent: [[Python Utils]]*

*← Previous: [[Avoid generating translation terms for terms already available in Django framework]]*

# Default generated settings

MagiCircles automatically generates some settings, including cache for some data, to avoid fetching them in database every time someone loads a page. If you followed the instructions to set up a project in your local or in production, you had to call `generate_settings` at some point, or set up a cron to call it every 24 hours. This is what this command does.

By default, the following settings will be generated / data will be cached.

| Saved/updated setting key | Description | Type |
|---------------------------|-------------|------|
| `STAFF_CONFIGURATIONS` | Staff configurations get cached (see [[Allow your staff team to change configurations]]) | Dict |
| `LATEST_NEWS` | Banners saved in staff configurations get cached (see "Latest news" below)<br>Banners to celebrate characters birthdays get cached (see "Favorite characters and other characters" and "Latest news" below) | Dict |
| `FAVORITE_CHARACTERS`, `OTHER_CHARACTERS_KEYS`, `FAVORITE_CHARACTERS_BIRTHDAYS`, `FAVORITE_CHARACTERS_BIRTHDAY_TODAY`, `FAVORITE_CHARACTERS_NAMES`, `{character_type}`, `{character_type}_BIRTHDAYS`, `{character_type}_BIRTHDAY_TODAY`, `{character_type}_NAMES` | Favorite characters and other characters options get cached (see "Favorite characters and other characters" below) |  Lists |
| `HOMEPAGE_ARTS` | See [[Background illustrations]] | List of dicts |
| `BACKGROUNDS` | See [[Background illustrations]] | List of dicts |
| `TOTAL_DONATORS` | Number of donators this month (See `DonateCollection` in [[Default collections]]) | Int |
| `DONATION_MONTH` | Details of the current donation month  (See `DonateCollection` in [[Default collections]])  | Dict with date (datetime), donations (int), percent_int (int), percent (float), reached_100_percent (bool) |
| `SEASONAL_SETTINGS` | Details of the current season (see [[Seasons]]) | Dict of season name → dict |
| `GENERATED_DATE` | Date when the settings were generated last | datetime |

As well as these which are only meant to be used by MagiCircles internally:

| Key | Description | Type |
|-----|-------------|------|
| `GENERATED_SHARE_IMAGES` | Collage images generated automatically from share images of items and used as share images for list views | Dict |
| `GENERATED_SHARE_IMAGES_LAST_DATE` | Last date share images were generated, to make sure they get re-generated every week | datetime |
| `PAST_ACTIVITY_TAGS_COUNT` | Number of activities posted under past tags, displayed when looking them up and used to hide past tags that were never used | Dict |

## Latest news

The rotating banners that show up on the homepage are called "latest news".

Some banners get added by default:

| Description | How many banners? | Links to | Configurable |
|-------------|-------------------|----------|--------------|
| **Banners from staff configurations** *(see [[Allow your staff team to change configurations]])* | 4 banners by default, but it's possible add as many banner settings as you want | Links setup in configuration | Using the staff configurations (see [[Allow your staff team to change configurations]] page (image, text, URL and wether the text shows up or not, if the image already has text) |
| **Birthdays of favorite characters and other characters** | 1 banner per character | Item URL of character's collection | <ul><li>How long they show up, default: 1 day before and 12 days after (by calling `getCharactersBirthdays` yourself, see [Customize default generated settings](#customize-default-generated-settings))</li><li>The image, by having a `birthday_banner` image field or property in the character's model</li></ul> |
| **Users who are celebrating their birthday today, sorted by popularity** | All on 1 banner | Full list of users who are celebrating today | How many users show up max? Default: limited to 4 (by calling `getUsersBirthdaysToday` yourself, see [Customize default generated settings](#customize-default-generated-settings) |
| **Seasonal limited hashtags** | 1 per limited hashtag | Activities posted using this tag | `activity_tag_banner` within season details, see [[Seasons]] |

### Add more latest news

Provide `LATEST_NEWS` to the dict. It will later be sorted by `priority`, so you can use that. Otherwise, your news will be displayed first.

Latest news is a list of dicts. Each dict contains the following keys:

| Key | Description | Default | Example |
|-----|-------------|---------|---------|
| `title` | Name of the banner. It's required even when it's not displayed for SEO purpose | **Required** | `Happy Birthday!` |
| `t_titles` | Dict with names translated in various languages | Displays value of `title` | `{'es': u'¡Feliz cumpleaños!' }` |
| `hide_title` | Should the title be displayed or not? It's useful to display it if the banner doesn't contain any text | Text is displayed | True |
| `url` | URL to link to | **Required** | `/cards/` |
| `ajax` | An Ajax URL to load in a modal | Only regular link | `/ajax/cards/?ajax_modal_only` |
| `image` | Banner image | No image, shows a background color or image | `banner1.png` |
| `background` | Background image. The difference with a regular image is that it can be cropped if needed, to keep the same aspect ratio as the other banners (displayed as `cover` in CSS) | No background image | `banner_background.png` |
| `color` | Background color. Will not show up if a background image or image is set | Site's color, see [[Website settings]] | `blue` |
| `css_classes` | CSS classes to add to the banner, to allow to design certain banners a certain way with LESS | None | 'important_banner blue_banner' |
| `priority` | A number that allows you to sort banners. The first banner is the most viewed. You can use negative values | 1 | 2 |

## Favorite characters and other characters

todo

# Set your own generated settings

`${PROJECT}/management/commands/generate_settings.py`:
```python
from magi.tools import generateSettings

def generate_settings():
    something = ...
    ...
    generateSettings({
        'SOMETHING': something,
        ...
    })
```

It's that simple!

#### Customize default generated settings

It's also possible to customize default generated settings by providing them yourself. Functions are available in `magi.tools` to call them yourself, see source code. **Values you provide have priority, dicts and lists get merged.**

One example is you can choose to display all donators instead of donators for this month only by calling `totalDonators` (instead of `totalDonatorsThisMonth` that gets called by default):

```python
from magi.tools import totalDonators

def generate_settings():
    total_donators = totalDonators()
    ...
    generateSettings(
        'TOTAL_DONATORS': total_donators,
        ...
    )
```




Some values shouldn't be calculated from the database every time, so it's recommended to write a script in `${PROJECT}/management/commands/generate_settings.py` that will update the settings and call that script in a cron or a scheduler.

```python
import datetime
from django.core.management.base import BaseCommand, CommandError
from django.conf import settings as django_settings
from django.utils import timezone
from magi.tools import (
    totalDonatorsThisMonth,
    latestDonationMonth,
    getStaffConfigurations,
    generateSettings,
    getUsersBirthdaysToday,
    
)
from sample import models

def generate_settings():

    now = timezone.now()
    two_days_ago = now - datetime.timedelta(days=2)

    print 'Get total donators'
    total_donators = totalDonatorsThisMonth() or '\'\''

    print 'Get latest donation month'
    donation_month = latestDonationMonth(failsafe=True)

    print 'Get staff configurations and latest news'
    staff_configurations, latest_news = getStaffConfigurations()

    print 'Show a banner for current and upcoming birthdays of characters'
    def get_name_image_url_from_character(character):
        card = models.Card.objects.filter(idol=character).filter(
            show_art_on_homepage=True).order_by('-i_rarity', '-release_date')[0]
        return character.first_name, card.art_original_url, character.item_url
    latest_news = getCharactersBirthdays(
        models.Idol.objects.all(),
        get_name_image_url_from_character,
        latest_news=latest_news,
        days_after=12, days_before=1,
        field_name='birthday',
    )

    print 'Show a happy birthday banner for the users whose birthday is today'
    latest_news = getUsersBirthdaysToday(
        staticImageURL('happy_birthday.png'),
        latest_news=latest_news,
        max_usernames=4,
    )

    print 'Add events to latest news'
    recent_events = models.Event.objects.get(end_date__gte=two_days_ago)
    latest_news += [{
        'title': event.name,
        'image': event.image_url,
        'url': event.item_url,
    } for event in recent_events]

    print 'Get the characters'
    all_idols = models.Idol.objects.all().order_by('name')
    favorite_characters = [(
        idol.pk,
        idol.name,
        idol.image_url,
    ) for idol in all_idols]

    print 'Get the backgrounds'
    backgrounds = [
	{
            'id': background.id,
            'thumbnail': background.thumbnail_image_url,
            'image': background.image_url,
      	    'name': background.name,
            'd_names': background.names,
        }
        for background in models.Background.objects.all()
    ]

    print 'Save generated settings'
    generateSettings({
        'LATEST_NEWS': latest_news,
        'TOTAL_DONATORS': total_donators,
        'DONATION_MONTH': donation_month,
        'STAFF_CONFIGURATIONS': staff_configurations,
        'FAVORITE_CHARACTERS': favorite_characters,
        'BACKGROUNDS': backgrounds,
    })

class Command(BaseCommand):
    can_import_settings = True

    def handle(self, *args, **options):
        generate_settings()
```

*Replace `sample` with your project's shortname.

ℹ️ If you want to show the total number of donators overall and not just this month, you can use `totalDonators` instead of `totalDonatorsThisMonth`.

And in your `${PROJECT}/settings.py`, use the generated values:

```python
from django.conf import settings as django_settings

TOTAL_DONATORS = django_settings.TOTAL_DONATORS
LATEST_NEWS = django_settings.LATEST_NEWS
FAVORITE_CHARACTERS = django_settings.FAVORITE_CHARACTERS
BACKGROUNDS = django_settings.BACKGROUNDS
```

You can add anything else in the generated settings and access them wherever you want using `django_settings.YOUR_THINGS`.

# → Next: [[Templates utils]]
