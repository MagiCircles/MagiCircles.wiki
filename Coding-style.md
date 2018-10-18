*↑ Parent: [[General recommendations]]*

## Don't concatenate translated strings

In some languages, the order of the words in a sentence might not be what you expect. If you force the order of words with concatenation, you make the translators' job very hard, if not impossible.

Example in python:
```python
context['greetings'] = _('Hello') + request.user.username + '!'
```
should be:
```python
context['greetings'] = _('Hello {name}!').format(name=request.user.username)
```

Example in template:
```html
{% trans 'Hello' %} {{ user.username }}!
```
should be:
```html
{% load tools %}
{% trans_format string='Hello {name}!' name=user.username %}
```

Note that in general, it is recommended to do that transformation in python and not in the template, since doing it in template requires the inclusion of the tools module, which adds a significant cost.

## Avoid calling functions in templates

While Django provides `templatetags`, it is recommended to avoid having too many `load` inside your template, especially when it's likely to be included multiple times (in a forloop for example), because they slow down the generation of the HTML page.

Instead, try to provide as much as possible of the logic behind your template in your python code, and add variables inside your context.

Example:
- Instead of:
  ```html
  {% load mytags %}
  <div>{% get_percent a b %}</div>
  ```
- Do:
  ```python
  context['percent'] = get_percent(a, b)
  ```
  ```html
  <div>{{ percent }}</div>
  ```

# → Next: [[Avoid generating translation terms for terms already available in Django framework]]