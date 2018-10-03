*↑ Parent: [[Tutorials]]*

*← Previous: [[Collections]]*

![](http://i.imgur.com/eWoovuB.png)

Unlike a collection, a page corresponds to a standalone page with its own function.

It's recommended to store the templates for your pages in `${PROJECT}/templates/pages/`.

To add a new page, in `${PROJECT}/settings.py`:

```python
ENABLED_PAGES['statistics'] = {
  'title': _('Statistics'),
  ...
}
```

The key corresponds to both the URL and the name of the function.

The function must be in `${PROJECT}/views.py`. The function must take a request and the url_variables (if any) and return a rendered HTML page.

In `views.py`:

```python
def statistics(request):
    context = getGlobalContext(request)
    context['statistics_data'] = ...
    return render(request, 'pages/statistics.html', context)
```

# ℹ︎ See also: [[Single pages settings]]

# → Next: [[Configuring the navbar]]