*↑ Parent: [[MagiModel utils]]*

*← Previous: [[MagiModel images and files]]*

# Date fields

Used to store a date, without time.

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    birthday = models.DateField(_('Birthday'), null=True)
```

![](https://i.imgur.com/cRPVoPY.png)

### Hide year

Set `SHOW_{}_YEAR` to `False`:

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    birthday = models.DateField(_('Birthday'), null=True)
    SHOW_BIRTHDAY_YEAR = False
```

ℹ️ There's no way to store a date without a year, so you will still have to enter one when adding/editing the item. If you want to allow to order by that date and ignore the year, just make sure you use the same year on all the items.

### Format

You can customize the way a date is displayed using `{}_FORMAT`:

`${PROJECT}/models.py`:
```python
class Test(MagiModel):
    some_date = models.DateField(_('Some date'), null=True)
    SOME_DATE_FORMAT = 'SHORT_DATE_FORMAT'
```

![](https://i.imgur.com/oRhKjKZ.png)

Available formats:

| Format | Example (English) |
|--------|-------------------|
| `DATE_FORMAT` | Feb. 14, 2023 |
| `YEAR_MONTH_FORMAT` | February 2023 |
| `MONTH_DAY_FORMAT` | February 14 |
| `SHORT_DATE_FORMAT` | 02/14/2023 |

***

# DateTime fields

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    release_date = models.DateTimeField(_('Release date'), null=True)
```

![](https://i.imgur.com/S0fa3BK.png)

ℹ️ The time will always be displayed in list / item views. If you only want to display a date without time, make sure you use a `DateField` and not a `DateTimeField`.

### Format

You can customize the way a date is displayed using `{}_FORMAT`:

`${PROJECT}/models.py`:
```python
class Test(MagiModel):
    some_date = models.DateTimeField(_('Some date'), null=True)
    SOME_DATE_FORMAT = { 'month': 'short' }
```

Available formatting options:

| Key | Default | Options |
|------|---------|---------|
| `year` | `numeric` | `numeric` (e.g., 2012), `2-digit` (e.g., 12) |
| `month` | `long` | `numeric` (e.g., 3), `2-digit` (e.g., 03), `long` (e.g., March), `short` (e.g., Mar), `narrow` (e.g., M) ⚠️ Two months may have the same narrow style for some locales (e.g. May's narrow style is also M) |
| `day` | `numeric` | `numeric` (e.g., 1), `2-digit` (e.g., 01) |
| `hour` | `numeric` | `numeric` (e.g., 1), `2-digit` (e.g., 01) |
| `minute` | `numeric` | `numeric` (e.g., 1), `2-digit` (e.g., 01) |

ℹ️ Customizing the format is done differently when displaying dates with or without time. That's because dates with time are displayed using Javascript.

## Specify time

By default, if you have a DateTimeField in your model, the form will only allow to change the date and not the time. It will then default to midnight UTC.

![](https://i.imgur.com/aLCghmw.png)

You have a couple options to specify the time:

- Have a default time in the code
- Allow users to set the time in the form

### Have a default time in the code

`date_times` in form's Meta allows to specify the default time (always UTC):

`${PROJECT}/forms.py`:
```python
class CardForm(AutoForm):
    ...
    class Meta(AutoForm.Meta):
        date_times = {
            'release_date': (15, 30),
        }
```

### Allow users to set the time in the form

![](https://i.imgur.com/RiBHMLy.png)

To show a field allowing to change the time, you can use `date_fields_with_time` in form's Meta.


`${PROJECT}/forms.py`:
```python
class CardForm(AutoForm):
    ...
    class Meta(AutoForm.Meta):
        date_fields_with_time = {
            'release_date': {},
        }
```

On creation, it will still default to the time specified in `date_times`. If no default is specified, the default will be 3pm in user's local timezone.

Options that can be specified in `date_fields_with_time`:

| Key | Description | Default |
|-----|-------------|---------|
| `minutes_interval` | Interval between available options. Example: `30` will show 1 pm, 1:30 pm, 2pm, 2:30pm, etc. | 60 |
| `manual_time` | Allows to enter time manually (format enforced: "15:00:00") | False |
| `default_timezone` | See [Specify timezones](#specify-timezones) | None (local) |
| `convert_default_to_timezone` | See [Specify timezones](#specify-timezones) | False |

Default: (minutes_interval = 60)

![](https://i.imgur.com/I952uYL.png)

Example with manual time:

`${PROJECT}/forms.py`:
```python
class CardForm(AutoForm):
    ...
    class Meta(AutoForm.Meta):
        date_fields_with_time = {
            'release_date': {
                'manual_time': True,
            },
        }
```

![](https://i.imgur.com/YaejutR.png)

## Specify timezones

By default, date time fields will be displayed in user's local time (in Javascript), alongside how long ago it was (or in how long it will be):

![](https://i.imgur.com/S0fa3BK.png)

When adding a new item, it will default to the user's local timezone too:

![](https://i.imgur.com/zy2Y3uv.png)

Once it's been added, anyone editing it will see the time in their own timezone.

ℹ️ Internally, date time fields are always saved in UTC time, and only converted to other timezones on display.

### How to setup default timezones?

You can change the default timezone(s) 3 ways:

| Where | Will be used in: | Display (Item view / List view) | Form (Add view / List view) | 
|-------|------------------|---------------------------------|-----------------------------|
| As **model setting** | | ✅2️⃣ | ✅3️⃣ |
| Saved per instance, in a **database** model field | | ✅1️⃣ | ✅1️⃣ |
| As a **form setting** | | ❌ | ✅2️⃣ |

###### As model settings

This should be used if specific timezones are relevant for specific things. For example: if you're listing the release date of a card in the Japanese version of a game, you may wan to display what time it was in Japan alongside the user's local time.

List all the timezones you'd like to display under the variable `{FIELD_NAME}_DEFAULT_TIMEZONES`:

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    release_date = models.DateTimeField(_('Release date'), null=True)
    RELEASE_DATE_DEFAULT_TIMEZONES = [ 'Asia/Tokyo' ]
```

###### Saved in database

This should only be done when the timezone is different for each item, and relevant for users to see. One example would be: a page where users create their own community event in their own timezone.

Add a `CharField` to store the timezone with field name `_{field_name}_timezone`:

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    release_date = models.DateTimeField(_('Release date'), null=True)
    _release_date_timezone = models.CharField(max_length=100, null=True)
```

A default timezone can also be specified here:

```python
    ...
    _release_date_timezone = models.CharField(max_length=100, default='Asia/Tokyo')
```

###### As form settings

This should be used if the default timezone is key to enter the right time, but not necessarily when displaying it to users: for example, when an event is announced on Twitter with Japan times listed, then it's easier if you enter that time in the form in Japan time by default.

Use the `default_timezone` settings under your form's `Meta`:

`${PROJECT}/forms.py`:
```python
class CardForm(AutoForm):
    ...
    class Meta(AutoForm.Meta):
        date_fields_with_time = {
            'release_date': {
                'default_timezone': 'Asia/Tokyo',
            },
        }
```


### Which timezone(s) get displayed/used?

#### **Display (Item view / List view):**

1. The user's **local** timezone always shows up first (Javascript)
2. If a timezone is saved in **database**, it will show up right under
3. Finally, all timezones in **model settings** will show up in the order they're listed

![](https://i.imgur.com/ozv8QaE.png)

#### **Form (Add view / List view):**

1. If there's a model field to save the timezone in the **database**:
    - when adding: the field's default value will be used
    - when editing: the timezone saved in the instance will be used
2. If no timezone was found, then it will fallback to the timezone set in **form settings**
3. If no timezone was found, it will fallback to the first timezone in the list of **model settings** timezones
4. Finally, if no timezone was found, it will show up in the user's local timezone (Javascript)

### How to make the default time the same worldwide, regardless of the timezone of the user adding the item?

When adding a new item, timezone field is auto set based on user's local timezone (Javascript).

It will not change the time, so if for example the default is 1pm, and the user lives in Tokyo, the default for that user will be 1pm Tokyo time (4am UTC).

You can change that by setting `convert_default_to_timezone` to True. In that case, it will show our user 10pm Tokyo time, which corresponds to 1pm UTC.

In other words:
- Is the default time in UTC? → change `convert_default_to_timezone` to `True`.
- Is the default time in the user's timezone? → Leave at `False`.

### How to get the full list of timezones?

```python
import pytz

print pytz.all_timezones
```

### Timezone utils

On any instance, you can access `display_{fieldname}_timezones` which will return which timezones will be displayed (in item / list views). The list is also accessible via `get_displayed_timezones`, which takes field name.

```python
card.display_release_date_timezones # ['Local time', 'Asia/Tokyo']
card.get_displayed_timezones('release_date') # ['Local time', 'Asia/Tokyo']
```

### Advanced

#### Don't display local timezone

You can override the `get_displayed_timezones` method on your instance to change which timezones get displayed, so you can remove `Local time` from that list there.

# → Next: [[BaseAccount model]]
