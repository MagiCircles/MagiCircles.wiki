*↑ Parent: [[Python utils]]*

*← Previous: [[Validators]]*

⚠️ This page is only relevant for translations of the site's interface elements (Ⓐ). For translations of data stored in the database, see [[Translate fields values in multiple languages]].

# Translations basics

To make a string translatable:

```python
from django.utils.translation import ugettext_lazy as _

title = _('Idol')
```

To format a translatable string:

```python
from magi.utils import __
message = __(_('I ate {total} apples'), total=5)
```

## ℹ️ See also [[Tutorials]] introduction, section "Ⓐ Translations of all the websites' interfaces".

# Translations utils

Utils with "😴" will return what's called a "lazy" string, which means it will only perform transformation when it's displayed to users. This is necessary in order to declare strings at global level, but display them in the right language based on the current user's language.

Utils with "🔥" will return the transformed string right away, which means they should only be called at dynamic level, ie in a function that will be called while the page is being loaded, and not at global level.

Utils with "🆗" are fine to call at global level and won't return a "lazy" string.

| | Name / Parameters | Description | Example |
|-|-------------------|-------------|---------|
|🔥| `getTranslation`<br><br>string, language | Gets a unicode translation in a given language | `getTranslation(_('Idol'), 'ja')`<br>→ `アイドル` |
|🔥| `getEnglish`<br><br>string | Gets the English unicode translation, which is useful if you have a variable and you don't know what's in it so you can't just write the string as is | `getEnglish( collection.title)`<br>→ `Idol` |
|🔥| `getAllTranslations`<br><br>string, unique=False, include_en=False | Returns a dict with all the unicode translations of a string. When unique=True, if in one language, the translation is the same as English, it won't get returned | `getAllTranslations(_('Idol'))`<br>→ `{ 'ja': 'アイドル', 'kr': '아이돌' }` |
|🔥| `markSafeFormat`<br><br>string, *args, **kwargs | Allows to format a string that contains HTML safely. | `markSafeFormat('<b>{}</b>', _('Idol'))`<br>→ `<b>{}</b>` |
|🔥| `getVerboseLanguage`<br><br>language | Gets translation of language name from language code | `getVerboseLanguage('es')`<br>→ `_('Spanish')` |
|😴| `lowerTranslation`<br><br>string | Will lowercase a translated term. | `_('Idol')`<br>→`idol` |
|😴| `joinTranslation`<br><br>strings, separator=u'', mark_safe=False | Joins a list of translated terms by putting a separator between each | `joinTranslation([ _('Idols'), _('Cards') ], separator=' / ')`<br>→ `Idols / Cards` |
|😴| `andJoinTranslation`<br><br>strings, mark_safe=False, language=None, or_=False | Joins a list of translated terms and separates them with a comma, except for the last 2 which will be separated by "and" (translated). `_or` allows to use `or` instead of `and` for the last 2. | `andJoinTranslation([ _('Cards'), _('Idols') ])`<br>→ `Cards and Idols` |
|🔥 | `getTranslatedName`<br><br>d, field_name='name', language=None | Takes an item or a dict/object that contains a field + its translations and returns the right value based on the current language | `getTranslatedName({ 'name': 'Maria', 'names': { 'ja': u'マリア' } }, language='ja')`<br>→ `マリア` |
|😴| `getTranslatedNameLazy` |  Same as `getTranslatedName` but lazy | |
|🆗| `translationURL`<br><br>value, from_language='en', to_language=None, with_wrapper=True, markdown=False, one_line=False, show_value=True, sentence=None | A URL to Google Translate to show the translation of a string | `translationURL( 'Some untranslated text', with_wrapper=False)`<br>→ [URL](https://translate.google.com/?sl=en&tl=ja&text=Some%20untranslated%20text&op=translate) |
|🆗| `openGoogleTranslateURL`<br><br>url, from_language='en', to_language=None | A URL to Google Translate that will translate an entire page from its URL | `openGoogleTranslateURL( 'https://idol.st/')` |
|🆗| `getLanguageImage`<br><br>language | Image URL of the flag that matches a given language | `getLanguageImage('it')`<br>![Italian](https://i.idol.st/static/img/language/it.png) |
|🆗| `notTranslatedWarning`<br><br>string | Takes a string and checks if it's translated. If it's not, shows a warning in DEBUG mode. | `noTranslatedWarning( 'Some untranslated text')`<br>→ `❌🌏 Some untranslated text` |
|🔥| `toHumanReadable`<br><br>string, capitalize=True, warning=False | Takes an untranslated string and transforms it into something that looks decent to display in English. Should usually only be used in pages that are not user-facing (staff-only, internal, debug). If it HAS to be user-facing, make sure you set warning=True | `toHumanReadable( 'a_cute_cat')`<br>→ `A cute cat` |

# → Next: [[Avoid generating translation terms for terms already available in Django framework]]