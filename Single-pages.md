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

The key corresponds to both the URL and the name of the function.

The function must be in `${PROJECT}/views.py`. The function must take a request and the url_variables (if any) and return a rendered HTML page.

In `${PROJECT}/views.py`:

```python
def statistics(request):
    context = getGlobalContext(request)
    context['statistics_data'] = ...
    return render(request, 'pages/statistics.html', context)
```

You should always call `getGlobalContext` to initialize the context before populating it with your own values.

The global context contains values you may be interested in using. Its content is currently undocumented, but you can print its content to see what you can use in it.

It's recommended to store the templates for your pages in `${PROJECT}/templates/pages/` and use `base.html` as your base like so:

`${PROJECT}/template/pages/statistics.html`:
```html
{% extends 'base.html' %}
{% block content %}
<div>{{ statistics }}</div>
{% endblock %}
```

It can also use other templates as a base, such as `ajax.html`, `sidebar.html`, etc. Refer to [[Templates utils]] for more.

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

In this example, the URL you'll need to type to access your page would look like this: `https://example.com/userstatistics/123/` (where 123 corresponds to the user_id).

See [[Single pages settings]] for more details.

# Multiple pages with the same base URL

You may want the same URL to be used with or without variables, or with or without Ajax. You can achieve that by providing a list of dictionaries instead of a single dictionary.

# Ajax pages

If your page will only be loaded via Ajax you should:

- Set `ajax` to `True` in the details of the page you're adding to `ENABLED_PAGES`
- Call `ajaxContext` in `magi.utils` to initialize the context
- Use `ajax.html` as your base template (in `extends`) Learn more about `ajax.html` base template in [[Templates utils]].

# Pages that can be loaded with or without Ajax

To initialize the context properly:

`${PROJECT}/views.py:`
```python
def statistics(request):
    context = ajaxContext(request) if request.path_info.startswith('/ajax/') else getGlobalContext(request)
    ...
```

You can provide `extends` as a variable in your context and use that variable in your template like so:

`${PROJECT}/views.py:`
```python
def statistics(request):
    ...
    context['extends'] = 'base.html' if not context['ajax'] else 'ajax.html'
    ...
```

`${PROJECT}/templates/pages/statistics.html`:
```html
{% extends extends %}
...
```

# ℹ︎ See also: [[Single pages settings]]

# → Next: [[Configuring the navbar]]