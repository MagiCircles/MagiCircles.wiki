*↑ Parent: [[Tutorials]]*

*← Previous: [[Collections]]*

![](http://i.imgur.com/eWoovuB.png)

Unlike a collection, a page corresponds to a standalone page with its own function.

To add a new page, in `${PROJECT}/settings.py`:

```python
ENABLED_PAGES['statistics'] = {
  'title': _('Statistics'),
  ...
}
```

The key corresponds to both the URL and the name of the view function, if any.

The view function allows you to add data in the context, or perform any logic in Python. It must be in `${PROJECT}/views.py` and take the current request and context, and URL variables as kwargs (if any) as parameters.

In `${PROJECT}/views.py`:

```python
def statistics(request, context):
    context['statistics_data'] = ...
```

If there's no view function provided, the template will simply be loaded without performing any more code. This can be useful for plain HTML pages.

The templates for your pages must be in `${PROJECT}/templates/pages/` and called the same name of your view (here, `statistics`).

`${PROJECT}/template/pages/statistics.html`:
```html
<div>{{ statistics_data }}</div>
```

- You can also make form pages with `as_form` set to True. In that case, you don't need to create a template file.
- You can make pages with a sidebar using `as_sidebar`. In that case, you also need to create `${PROJECT}/templates/include/{name}_sidebar.html`.
- It can be an ajax page, set `ajax` to True.
- Other options are available, check [[Single pages settings]].

# Pages with variables in the URL

Your page can take variables within the URL like so:

`${PROJECT}/settings.py`:
```python
...
ENABLED_PAGES['userstatistics'] = {
    'url_variables': [
        ('user_id', '\d+'),
    ],
}
```

`${PROJECT}/views.py`:
```python
def userstatistics(request, context, user_id):
    context['statistics_data'] = getStatistics(user_id, ...)
```

In this example, the URL you'll need to type to access your page would look like this: `https://example.com/userstatistics/123/` (where 123 corresponds to the user_id).

See [[Single pages settings]] for more details.

# Multiple pages with the same base URL

You may want the same URL to be used with or without variables, or with or without Ajax. You can achieve that by providing a list of dictionaries instead of a single dictionary.

# Make the entire view yourself, from context to template

This is generally not recommended.

You can set `boilerplate` to False in your page's settings in `ENABLED_PAGES`. In that case, the function in `view.py` will not take `context` as a parameter, and it's expected that your function takes care of calling render.

`${PROJECT}/settings.py`:
```python
ENABLED_PAGES['statistics'] = {
  'title': _('Statistics'),
  'boilerplate': False,
  ...
}
```

`${PROJECT}/views.py`:
```python
from django.shortcuts import render
from magi.utils import getGlobalContext

def statistics(request):
    context = getGlobalContext(request)
    context['statistics_data'] = ...
    return render(request, 'pages/statistics.html', context)
```

`${PROJECT}/template/pages/statistics.html`:
```html
{% extends 'base.html' %}
{% block content %}
<div>{{ statistics_data }}</div>
{% endblock %}
```

You should always call `getGlobalContext` to initialize the context before populating it with your own values.

The global context contains values you may be interested in using. Its content is currently undocumented, but you can print its content to see what you can use in it.


# ℹ︎ See also: [[Single pages settings]]

# → Next: [[Configuring the navbar]]