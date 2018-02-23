*← Previous: [[Python utils]]*

MagiCircles provides a set of utility functions for templates. You can load them using `tools`:

```html
{% load tools %}
```

Note that using template tags, either provided ones below or your own, adds a significant loading cost. See ⎡[[Avoid calling functions in templates]]⎦.

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| addint | Concatenate an integer at the end of a string | string, int | string |
| anon_format | Same than `format` but parameters that are not named. Equivalent of `'hello {}'.format('Deby')` | string, **kwargs | string |
| call | Call a function | function, parameter | returns the returned value after the function has been called |
| callWithContext | Takes a dict that contains a function, calls it with the current context, up to 3 parameters and stores the returned value in `result_of_callwithcontext` in the context | dict, function (= string name key in dict), p1=None, p2=None, p3=None | None |
| format | Format a string with the given dictionary. Equivalent of: `'hello {name}!'.format(name='Deby')` | string, **kwargs | string |
| getattribute | Gets an attribute of an object dynamically from a string name | value, arg | the attribute |
| isList | Is `thing` a list? | thing | bool |
| isnone | Return True if the value is `None` | value | bool |
| mod | Is a divisible by b? | a, b | a % b == 0 |
| modelName | Takes an instance of a django model and returns the string name | thing | string |
| orcallable | Will check if a variable is callable and call it, or just return it if it's not. Will also translate it if needed. | var_or_callable | value |
| padzeros | Pad an integer with zeros | value, length | string |
| split | Returns a list of strings from a string | string, splitter=',') | list |
| startswith | Check if a string starts with another string | string, string | bool |
| t | Translated string for terms in `django_translated`, see ⎡[Avoid generating translation terms for terms already available in Django framework](#avoid-generating-translation-terms-for-terms-already-available-in-django-framework)⎦ | string | localized string |
| times | Create a range from 0 to value | value | list of integers |
| trans_anon_format | Same than `trans_format` but parameters that are not named. Equivalent of `_('hello {}').format('Deby')` | string, **kwargs | string |
| trans_format | Same than `format` but with a translated string. Equivalent of `_('hello {name}!').format(name='Deby')` | string, **kwargs | string |

# → Next: [[Javascript utils]]