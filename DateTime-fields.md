*↑ Parent: [[MagiModel utils]]*

*← Previous: [[MagiModel images]]*

# Specify time

By default, if you have a DateTimeField in your model, the form will only allow to change the date and not the time. It will then default to midnight UTC.

You have a couple options to specify the time:

- Specified in the code, will be set automatically for all on save
- Specified in the form itself

###### In the code

`date_times` in form's Meta allows to specify the default time (UTC):

`${PROJECT}/forms.py`:
```python
class CardForm(AutoForm):
    ...
    class Meta(AutoForm.Meta):
        date_times = {
            'release_date': (15, 30),
        }
```

###### In the form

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

On creation, it will still default to the time specified in `date_times`, if any.

Options that can be specified in date_fields_with_time:

| Key | Description |
|-----|-------------|
| minutes_interval | Interval between available options. Example: `30` will show 1 pm, 1:30 pm, 2pm, 2:30pm, etc. |
| default_timezone | Default selected timezone when filling the form. Can also be specified or saved in [[MagiModel]]. |

On creation, timezone field is auto set based on user's local timezone (Javascript). It will not change the time, so if for example the default is 3pm, it will be 3pm in the user’s timezone.

Date time fields are always saved in UTC.

# Timezones

By default, date time fields will be displayed in user's local time (in Javascript).

Other timezone(s) can be specified and displayed below user's local time using `{FIELD_NAME}_DEFAULT_TIMEZONES`:

${PROJECT}/models.py:
```python
class Card(MagiModel):
    release_date = models.DateTimeField(_('Release date'), null=True, db_index=True)
    RELEASE_DATE_DEFAULT_TIMEZONES = [ 'Asia/Tokyo' ]
```

![](https://i.imgur.com/ozv8QaE.png)

It's also possible to save the timezone within the model itself, if it varies from instance to instance:

${PROJECT}/models.py:
```python
class Card(MagiModel):
    release_date = models.DateTimeField(_('Release date'), null=True, db_index=True)
    _release_date_timezone = models.CharField(max_length=32, default='UTC')
```

#### Timezone utils

`display_{fieldname}_timezones` will return which timezones will be displayed. Also accessible via `get_displayed_timezones`, which takes field name.

```python
card.display_release_date_timezones # ['Local time', 'Asia/Tokyo']
card.get_displayed_timezones('release_date') # ['Local time', 'Asia/Tokyo']
```

# → Next: [[BaseAccount model]]
