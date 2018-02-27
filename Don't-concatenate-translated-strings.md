*↑ Parent: [[General recommendations]]*

*← Previous: [[Optimize queries]]*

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

# → Next: [[Avoid generating translation terms for terms already available in Django framework]]