*↑ Parent: [[Tutorials]]*

*← Previous: [[Translations]]*

1. Enable StaffConfiguration collection:

    ```python
    from magi.magicollections import StaffConfigurationCollection as _StaffConfigurationCollection

    class StaffConfigurationCollection(_StaffConfigurationCollection):
        enabled = True
    ```

2. If you don't have already, create a script to [[use generated settings]] and add it to your crontab (See [[Production Environment]]).

3. Add to your generated settings:

    ```python
    from magi.tools import totalDonators, getStaffConfigurations

    ...
            print 'Get staff configurations'
            staff_configurations, latest_news = getStaffConfigurations()

    ...
    STAFF_CONFIGURATIONS = ' + unicode(staff_configurations) + u'\n\
    ```

    If your generate settings script generates latest_news, make sure it concatenates them to the `latest_news` given by `getStaffConfigurations`.

4. Add to your `sample/settings.py`:

```python
from django.conf import settings as django_settings

STAFF_CONFIGURATIONS = django_settings.STAFF_CONFIGURATIONS
```

# → Next: [[Recommendations]]