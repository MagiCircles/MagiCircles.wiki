*↑ Parent: [[Advanced tutorials]]*

*← Previous: [[Activities tabs]]*

![Corner popup: simple example](https://i.imgur.com/aT0jai3.png)
![Corner popup: more complex example](https://i.imgur.com/qsP73MY.png)

You can add corner popups to any page that's not loaded in Ajax.

To do so, simply add a value to the dictionary called `corner_popups` already available in your context.

# Where to insert a corner popup?

## In your global context

`${PROJECT}/settings.py`:
```python
from .utils import globalContext

GET_GLOBAL_CONTEXT = globalContext
```

`${PROJECT}/utils.py`:
```python
from magi.utils import globalContext as magiGlobalContext

def globalContext(request):
    context = magiGlobalContext(request)
    context['corner_popups']['test'] = {
        'title': _('I\'m a corner popup!'),
    }
    return context
```

## In any [[MagiCollection]] view

`${PROJECT}/magicollections.py`:
```python
class CardCollection(MagiCollection):
    class ListView(MagiCollection.ListView):
        def extra_context(self, context):
            super(CardCollection.ListView, self).extra_context(context)
            context['corner_popups']['test'] = {
                'title': _('I\'m a corner popup!'),
            }
```

## In a [[single page|Single pages]]

`${PROJECT}/views.py`:
```python
from magi.utils import getGlobalContext

def example(self, request):
    context = getGlobalContext(request)
    context['corner_popups']['test'] = {
        'title': _('I\'m a corner popup!'),
    }
    return render(request, 'pages/example.html', context)
```

# Customize the popup

![Corner popup: more complex example](https://i.imgur.com/qsP73MY.png)

Variables:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| `title` | Translated title of the popup. | Required | `_('Hello!')` |
| `image` | Image to be shown on the right side of the popup. | None | 'clippy.jpg' |
| `image_overflow` | Can add a cool effect that makes your image overflow from the corner popup. See below for example. | False | |
| `content` | A smaller translated text displayed under the title. | None | `_('How are you?')` |
| `buttons` | A dictionary of dictionaries with details of buttons to be added under the content. | None | See below. |
| `allow_close_once` | Shows a button to let the user dismiss the popup once. Recommended. | False | |
| `allow_close_remind` | Shows a button that lets the user dismiss the popup for a number of days. | None | 5 |
| `allow_close_forever` | Shows a button that lets the user dismiss the popup forever. | False | |

ℹ️ Whether the popup should show up or be hidden is saved in the local storage of the user's browser. This means:
- The feature will work for users that are not authenticated as well.
- If the user uses a different browser or a different device, the corner popup will show up until they use a dismiss button again on that browser or device.

Corner popup with `image_overflow`:

![Corner popup with overflow](https://i.imgur.com/lZgT2pA.png)

Buttons are configured using a dictionary of dictionaries.

Variables in the dictionaries per button:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| `title` | The translated title of the button. | Required | `_('About')` |
| `url` | The URL that the button leads to when clicked. Always opens in a new tab. | Required | `'/about/'` |
| `classes` | A list of classes to be used for the button. | `['btn', 'btn-main', 'btn-lg']` | |
| `ajax_url` | An Ajax URL that the button leads to when clicked. Opens in a modal. | None | `/ajax/about/` |
| `ajax_title` | Title of the modal in which the content loaded by `ajax_url` shows up. | Value of `title` | `_('Hello')` |

## Example:

```python
from collections import OrderedDict

context['corner_popups']['tutorial'] = {
    'title': _('Did you know?'),
    'content': _('You can click on any hashtag to see activities tagged with this hashtag!'),
    'image': 'clipper.png',
    'image_overflow': True,
    'buttons': OrderedDict([
        ('tryit', {
            'url': '/activities/',
            'title': _('Try it!'),
        }),
    ]),
    'allow_close_once': True,
    'allow_close_remind': 5,
    'allow_close_forever': True,
}
```

# → Next: [[More]]