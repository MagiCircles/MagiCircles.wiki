*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Store Markdown texts]]*

Most fields that contain English text and are visible to users will need to be translated. MagiCircles has simple support for translatable fields.

To provide translations of a field:

1. Add a [[dictionary field|]] to the model with the same name but with an `s` at the end.
2. Provide the list of languages as choices.
3. Specify the list of translated fields in the MagiCollection.

`${PROJECT}/models.py`:
```python
from django.conf import settings as django_settings

TRANSLATION_LANGUAGES = [ l for l in django_settings.LANGUAGES if l[0] != 'en' ]

class Character(MagiModel):
    ...
    liked_food = models.CharField(_('Liked food'), max_length=100, null=True)
    LIKED_FOODS_CHOICES = TRANSLATION_LANGUAGES
    d_liked_foods = models.TextField(_('Liked food'), null=True)
```

`${PROJECT}/magicollections.py`:
```python
class CharacterCollection(MagiCollection):
    ...
    translated_fields = ('liked_food',)
```

If you follow these 3 steps, your form will look like this:

![Form with translated field](https://i.imgur.com/xaPyqvE.png)

And a new button below the item will be available to translators and database maintainers:

![Button to translate](https://i.imgur.com/GRoqlXF.png)

It leads to a form to translate. The languages shown by default correspond to the languages listed when the translators role is given to users.

![Translation form, Spanish](https://i.imgur.com/0Q9FQd0.png)

If no languages are specified or if the "See all languages" is clicked, fields for all the languages will be shown:

![Translation form with all languages](https://i.imgur.com/ifFDwsN.png)

# → Next: [[Store JSON]]