*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Store Markdown texts]]*

### Make any field translatable

Most fields that contain English text and are visible to users will need to be translated. MagiCircles has simple support for translatable fields.

For example, this is the details of a character in English, German and Chinese (click to see more):

[![Details of a character in English, German and Chinese](https://i.imgur.com/ySpY8HY.png)](https://i.imgur.com/ySpY8HY.png)

To provide translations of a field:

1. Add a [[dictionary field|Store dictionaries]] to the model with the same name but with an `s` at the end.
2. Provide the list of languages as choices using `{}S_CHOICES`.
3. Specify the list of translated fields in the MagiCollection.

`${PROJECT}/models.py`:
```python
from django.conf import settings as django_settings
from magi.item_model import ALL_ALT_LANGUAGES

class Character(MagiModel):
    ...
    liked_food = models.CharField(_('Liked food'), max_length=100, null=True)
    LIKED_FOODS_CHOICES = ALL_ALT_LANGUAGES
    d_liked_foods = models.TextField(_('Liked food'), null=True)
```

ℹ️  If your text is longer, use `TextField` instead of `CharField` in the first line. In that case, you may also want to allow Markdown. See below ["Translate markdown fields"](#translate-markdown-fields).

`${PROJECT}/magicollections.py`:
```python
class CharacterCollection(MagiCollection):
    ...
    translated_fields = ['liked_food']
```

If you follow these steps, your form will look like this:

![Form with translated field](https://i.imgur.com/xaPyqvE.png)

And a new button below the item will be available to translators and database maintainers:

![Button to translate](https://i.imgur.com/GRoqlXF.png)

It leads to a form to translate. The languages shown by default correspond to the languages listed when the translators role is given to users.

![Translation form, Spanish](https://i.imgur.com/0Q9FQd0.png)

If no languages are specified or if the "See all languages" is clicked, fields for all the languages will be shown:

![Translation form with all languages](https://i.imgur.com/ifFDwsN.png)

If a value is available in a language but not English and the user has that language in the list of languages they can speak, the form will show that value as a help text for English:

![Translation form with value in Spanish but not English](https://i.imgur.com/CXio8aE.png)

ℹ️  It will also always show the values in all source languages.

***

This is what the default item view will look like when all the translations are available:

[![Details of a character in English, German and Chinese](https://i.imgur.com/ySpY8HY.png)](https://i.imgur.com/ySpY8HY.png)

However, if translators have not provided a translated value yet, the value will be shown as a link to Google translate to see the value in that language:

![Item view with link to Google translate](https://i.imgur.com/3WY5LsZ.png)

![Google translate](https://i.imgur.com/jbeHWys.png)

For languages in [[LANGUAGES_CANT_SPEAK_ENGLISH|Website settings]], the field will be hidden completely.

***

A translations page exists at `/translations/` to help translators know which terms still need to be translated. See the [user documentation](https://github.com/MagiCircles/Circles/wiki/Translators-guide) for more information.

***

### Access the translations

A handy shortcut allows to retrieve the right translation based on the user's language:

```python
character = models.Character(id=1)

print character.liked_food # "Mac and cheese"

print character.t_liked_food # "Macarrones con queso"
```

The utilities of [[dictionary fields|Store dictionaries]] are also available (when using translated values in dictionaries):

```python
character.liked_foods # { 'es': 'Macarrones con queso', 'ru': 'Макароны с сыром' }
character.add_d('liked_foods', 'ja', u'マカロニ・アンド・チーズ')
```

***

### List of language choices

- `ALL_ALT_LANGUAGES` can be used to allow any language (other than English, which is stored in the main field).
- `NON_LATIN_LANGUAGES` can be used to only allow languages that have a different charset. This is useful for characters names, for example.
- Provide your own:

```python
from magi.item_model import ALL_LANGUAGES

GAME_LANGUAGES = [
    (_code, _verbose) for _code, _verbose in ALL_LANGUAGES
    if _code in [ 'ja', 'zh-hant', 'kr' ]
]
```

You should make sure you only list the languages that need a translation. For example, character names will need a translated version for languages that use a different charset such as Russian or Chinese, but not for other languages.

In that case, you can limit the languages like so:

`${PROJECT}/models.py`:
```python
from magi.item_model import NON_LATIN_LANGUAGES

class Character(MagiModel):
    ...
    name = models.CharField(_('Name'), max_length=100, null=True)
    NAMES_CHOICES = NON_LATIN_LANGUAGES
    d_names = models.TextField(_('Name'), null=True)
```

Example of character name in multiple languages:
- English + most latin languages: Kasumi Toyama
- Japanese: 戸山 香澄
- Chinese: 户山 香澄
- Korean: 토야마 카스미
- Russian: Касуми Тояма

***

### Source languages

By default, the source language is assumed to be English. It's possible to specify other languages as sources using `{}_SOURCE_LANGUAGES`:

`${PROJECT}/models.py`:
```python
class Character(MagiModel):
    ...
    liked_food = models.CharField(_('Liked food'), max_length=100, null=True)
    LIKED_FOOD_SOURCE_LANGUAGES = [ 'ja', 'kr' ]
    LIKED_FOODS_CHOICES = ALL_ALT_LANGUAGES
    d_liked_foods = models.TextField(_('Liked food'), null=True)
```

ℹ️  English will **always** be considered one of the source languages, even if you provide other source languages.

You can access the list of source languages using `get_field_translation_sources`:

```python
models.Idol.get_field_translation_sources('name')
# [ 'ja', 'ru', 'zh-hans', 'zh-hant', 'kr', 'th']
```

***

### Translate markdown fields

If the field that needs to be translated can be formatted in Markdown, it's possible to combine both [[dictionary fields|Store dictionaries]] and [[Markdown fields|Store Markdown texts]] like so:

`${PROJECT}/models.py`:
```python
class Character(MagiModel):
    ...
    m_description = models.TextField(_('Description'), null=True)
    M_DESCRIPTIONS_CHOICES = TRANSLATION_LANGUAGES
    d_m_descriptions = models.TextField(_('Description'), null=True)
```

***

### Customize the translation form

`${PROJECT}/magicollections.py`:
```python
class CharacterCollection(MagiCollection):
    ...
    class EditView(MagiCollection.EditView):
        def to_translate_form_class(self):
            super(CharacterCollection.EditView, self).to_translate_form_class()
            self._translate_form_class = forms.to_translate_character_form_class(self._translate_form_class)
```

`${PROJECT}/forms.py`:
```python
def to_translate_character_form_class(cls):
    class _TranslateCharacterForm(cls):
        extra_field = ...
        class Meta(cls.Meta):
            fields = ['extra_field'] + cls.Meta.fields
    return _TranslateCharacterForm
```

***

### Sort by a language's value

If you want to be able to order by the value of the translated fields or need to access them directly from MySQL queries, you can also save the translations in separate fields:

```python
class Character(MagiModel):
    ...
    liked_food = models.CharField(_('Liked food'), max_length=100, null=True)
    japanese_liked_food = models.CharField(string_concat(_('Liked food'), ' (', t['Japanese'], ')'), max_length=100, null=True)
    taiwanese_liked_food = models.CharField(string_concat(_('Liked food'), ' (', t['Taiwanese'], ')'), max_length=100, null=True)

```

It's also possible to have both a dictionary for some languages and some languages in their own fields for the same field. The behavior will be the same.


# ℹ︎ See also: [[Translations]]

# → Next: [[Store JSON]]