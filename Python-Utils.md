*↑ Parent: [[Utils]]*

*← Previous: [[Form utils]]*

Python utility functions are in `magi.utils`.

```python
from magi.utils import ordinalNumber

print ordinalNumber(1) # 1st
```

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| AttrDict | Make a python dictionary act like an object (ie you can do `the_dict.something` instead of `the_dict['something']`) | dict | AttrDict object |
| ajaxContext | Lighter than globalContext, with just what's needed for an ajax view | request | dict |
| cuteFormFieldsForContext | See ⎡[[CuteForm]]⎦. | cuteform_fields, context, form=None | None |
| custom_item_template | To be used in MagiCollections when using a custom template instead of the default one. | view | string |
| dumpModel | Take an instance of a model and transform it into a dictonary with all its info (easily flattenable). Allows to delete an instance without losing data (used by Report collection) | instance | dictionary |
| emailContext | Lighter than globalContext, with just what's needed for an ajax view | request | dict |
| getCurrentEvents | For models that have a start and end date, will return current events | queryset, prefix='', ends_within=0, starts_within=0, start_field_name='start_date', end_field_name='end_date' | queryset |
| getEventStatus | Can be useful for anything that has a start date and end date (If ends_within and starts_within are not specified, `starts_soon` and `ended_recently` will never be returned) | start_date, end_date, ends_within=0, starts_within=0) | String: invalid / future / starts_soon / current / ended_recently / ended |
| getAccountIdsFromSession | Get the list of account ids of the currently logged in user | request | list of ids |
| getAge | Return the age of someone/something from a birth date. When using formatted, will return a translated string "5 years old" | birthdate, formatted=False | int or string |
| getTranslatedName | Retrieve a t_ from a dict when thing and d_things exist in the dict | d, field_name='name', language=None | unicode |
| globalContext | Default context required by MagiCircles | request | dict |
| jsv | Transform any python value into a dumpable Javascript variable. The returned value should then be added to the `js_variables` dict in context. | value | string |
| justReturn | Returns a lambda that takes whatever and returns the same value. May be useful in MagiCollections when you want to override a method but ignore its parameters and return the same constant value. | value | lambda |
| matchesTemplate | Tells you if a string matches a template and returns the matches. Templates can use `{}` variables or `{named}` variables. | template, string | list or dict of matches |
| modelHasField | Does this model class contain the field field_name in database? | model, field_name | bool |
| ordinalNumber | Returns 1st, 2nd, 3rd, 4th, etc. Not localized. | n | string |
| propertyFromCollection | To be used in a view, will set the value to the value in the parent collection | property_name | any |
| randomString | Generates a random string | length, choice=(string.ascii_letters + string.digits) | string |
| redirectToProfile | Raises an exception that will make the current request redirect to the profile of the authenticated user. If specified, will redirect to a specific account anchor within the profile. | request, account=None | None (raises an exception) |
| redirectWhenNotAuthenticated | Will check if the current user is authenticated, and if not, will redirect to the signup page with `next` set as the `current_url` | request, context, next_title=None | None (raises an exception) |
| send_email | Send an email. If you pass a context, make sure you call `emailContext` (from `magi.utils`), make a copy and add your context to it. The template file must be in `template/emails` and must exist in `.txt` and `.html` version. It's recommended to use `emails/base.html` for the HTML version. Learn more in [[Templates utils]]. | subject, template_name, to=[], context={}, from_email=django_settings.AWS_SES_RETURN_PATH | None |
| setSubField | Mostly used when overriding `to_fields`. See ⎡[[MagiFields]]⎦. | fields, field_name, value, key='icon' | None (updates fields in place) |
| simplifyMarkdown | Makes Markdown more human readable while keeping it pure text. | markdown_string, max_length=None |  string |
| staticImageURL | Returns the full URL of a static asset (in `${PROJECT}/static/img/...`) | path, folder=None, extension=None | string |
| templateVariables | Extract the list of variable keys of a given formattable string. Example: `templateVariables('hello {name}, do you like {thing}?')` will return `['name', 'thing']` | string | list of strings |
| torfc2822 | Date format frequently used in Javascript | date | string |
| tourldash | Takes any string and returns a URL-friendly string. Example: "Hi! You're awesome." becomes "Hi-You-re-awesome" | string | string |

# ↓ Content

- [[String utils]]
- [[Access MagiCollections]]
- [[Optimize images with TinyPNG]]
- [[Validators]]
- [[Translations utils]]
- [[Avoid generating translation terms for terms already available in Django framework]]
- [[Use generated settings]]


# → Next: [[Templates utils]]