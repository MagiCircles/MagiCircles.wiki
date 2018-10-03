*↑ Parent: [[General recommendations]]*

*← Previous: [[Avoid calling functions in templates]]*

Some values shouldn't be calculated from the database every time, so it's recommended to write a script in `${PROJECT}/management/commands/generate_settings.py` that will update the settings and call that script in a cron or a scheduler.

```python
import time
from django.core.management.base import BaseCommand, CommandError
from django.utils import timezone
from django.conf import settings as django_settings
from magi.tools import totalDonators
from . import models

def generate_settings():

        print 'Get total donators'
        total_donators = totalDonators()

        print 'Get the latest news'
        current_events = models.Event.objects.get(end__lte=timezone.now())
        latest_news = [{
            'title': event.name,
            'image': event.image_url,
            'url': event.item_url,
        } for event in current_events]

        print 'Get the characters'
        all_idols = model.Idol.objects.all().order_by('name')
        favorite_characters = [(
            idol.pk,
            idol.name,
	    idol.image_url,
        ) for idol in all_idols]

        print 'Save generated settings'
        s = u'\
import datetime\n\
TOTAL_DONATORS = ' + unicode(total_donators) + u'\n\
LATEST_NEWS = ' + unicode(latest_news) + '\n\
FAVORITE_CHARACTERS = ' + unicode(favorite_characters) + '\n\
GENERATED_DATE = datetime.datetime.fromtimestamp(' + unicode(time.time()) + u')\n\
'
        print s
        with open(django_settings.BASE_DIR + '/' + django_settings.SITE + '_project/generated_settings.py', 'w') as f:
            print >> f, s
        f.close()

class Command(BaseCommand):
    can_import_settings = True

    def handle(self, *args, **options):
        generate_settings()
```

And in your `${PROJECT}/settings.py`, use the generated values:

```python
from django.conf import settings as django_settings

...

TOTAL_DONATORS = django_settings.TOTAL_DONATORS
LATEST_NEWS = django_settings.LATEST_NEWS
FAVORITE_CHARACTERS = django_settings.FAVORITE_CHARACTERS
```

# → Next: [[Models recommendations]]