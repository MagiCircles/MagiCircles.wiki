*↑ Parent: [[MagiModel utils]]*

*← Previous: [[MagiModel images]]*

Date time fields are always saved in UTC.

## Timezone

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
