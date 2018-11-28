*↑ Parent: [[Advanced tutorials]]*

*← Previous: [[Roles and permissions]]*

Most of the website can be configured via [[Website settings]]. But some configurations might change more often than developers want to deploy new versions to production.

For this reason, MagiCircles provides "Staff configurations" which are stored in the database and can be configured via the website itself.

![](https://i.imgur.com/kFanWs3.png)

The staff configurations are then cached and updated every 24 hours via the [[generated settings|Use generated settings]].

1. Enable StaffConfiguration collection in `${PROJECT}/magicollections.py`:

    ```python
    from magi.magicollections import StaffConfigurationCollection as _StaffConfigurationCollection

    class StaffConfigurationCollection(_StaffConfigurationCollection):
        enabled = True
    ```

2. If you don't have already, create a script to [[use generated settings]] and add it to your crontab (See [[Production Environment]]).

3. Add to your generated settings `${PROJECT}/management/commands/generate_settings.py`:

    ```python
    from magi.tools import totalDonators, getStaffConfigurations

    ...
            print 'Get staff configurations'
            staff_configurations, latest_news = getStaffConfigurations()

    ...
            generateSettings({
                'STAFF_CONFIGURATIONS': staff_configurations,
                ...
            })
    ```

    If your generate settings script generates latest_news, make sure it concatenates them to the `latest_news` given by `getStaffConfigurations`.

4. Add to your `${PROJECT}/settings.py`:

```python
from django.conf import settings as django_settings

STAFF_CONFIGURATIONS = django_settings.STAFF_CONFIGURATIONS
```

5. The first time you enable staff configurations, on your local or in production, as well as whenever a new language gets added to the website, the database can be populated using:

```shell
python manage.py populate_staffconfigurations
```

## Add your own configuration variables

1. Add the new configuration via the web interface, both on your local and in production.

    ![](https://i.imgur.com/P6McaZH.png)

    - The key is what's used within the code. It's recommended but not enforced to use lowercase snake case strings (`foo_bar`).

    - The name is a verbose name for staff members. It can give details about where it's used.

    - `Is long`, `Is markdown` and `Is boolean` are just a way to display the right form fields when staff will fill the value.

1. Use it in Python:

```python
from django.conf import settings as django_settings

# Not per language:
print django_settings.STAFF_CONFIGURATIONS.get('max_level', 0)

# Per language:
print django_settings.STAFF_CONFIGURATIONS.get('team_introduction', {}).get(request.LANGUAGE_CODE, 'default')
```

1. Use it in a template:

```html
{# Not per language: #}

{% if staff_configurations.max_level %}
<span>{{ staff_configurations.max_level }}</span>
{% endif %}

{# Per language: #}

{% if staff_configurations.team_introduction and staff_configurations.team_introduction|getattribute:LANGUAGE_CODE %}
<p>{{ staff_configurations.team_introduction|getattribute:LANGUAGE_CODE }}</p>
{% endif %}
```

***

You can also create a script to add the staff configurations like so:

`${PROJECT}/management/commands/populate_staffconfigurations_${PROJECT}.py`:
```python
from django.core.management.base import BaseCommand, CommandError
from magi.utils import LANGUAGES_DICT
from magi.management.commands.populate_staffconfigurations import create

class Command(BaseCommand):
    can_import_settings = True

    def handle(self, *args, **options):

        ##################################
        # Translatable

        for language in LANGUAGES_DICT.keys():
            create({
                'key': 'card_skill_template',
                'verbose_key': 'Template of card skills, must contain {percent} and {bonus}',
                'is_markdown': True,
                'is_long': True,
                'i_language': language,
            })

        ##################################
        # Non translatable

        create({
            'key': 'max_song_length',
            'verbose_key': 'Maximum length of a song, in seconds',
        })
        create({
            'key': 'allow_emojis_card_tags',
            'verbose_key': 'Are emojis allowed in cards tags?',
            'is_boolean': True,
        })
```

On your local or in production, when this script gets added, whenever it gets updated to add new configurations, as well as whenever a new language gets added to the website, you'll need to populate the database like so:

```shell
python manage.py populate_staffconfigurations_${PROJECT}
```

# → Next: [[Custom users preferences and settings]]