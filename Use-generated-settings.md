*↑ Parent: [[Python Utils]]*

*← Previous: [[Avoid generating translation terms for terms already available in Django framework]]*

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
