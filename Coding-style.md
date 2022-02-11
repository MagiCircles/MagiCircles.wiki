*↑ Parent: [[More]]*

*← Previous: [[List of common MagiCircles prefixes]]*

1. [All languages](#all-languages)
    1. [Naming](#naming)
    2. [Spacing](#spacing)
    3. [Commenting](#commenting)
2. [Python](#python)
    1. [Models](#models)
3. [Commit messages](#commit-messages)

# All languages

- **Indent with 4 spaces**, no tab.

- For any **user-facing text** such as model field names, help text, etc, as well as code comments, use [sentence case](https://user-images.githubusercontent.com/722281/40403206-50daf114-5e8b-11e8-83a1-dfa95b7b687d.png):
    - `Join The Community!` → `Join the community!`
    - `Favorite Cards` → `Favorite cards`

- **Group** related logic together and separate with new lines:

    Instead of:
    ```python
     total_strawberries = 0
     total_bananas = 0
    for strawberry in strawberries:
        total_strawberries += 1
    for banana in bananas:
        total_bananas += 1
    ```

    Do:
    ```python
    total_strawberries = 0
    for strawberry in strawberries:
        total_strawberries += 1

    total_bananas = 0
    for banana in bananas:
        total_bananas += 1
    ```

## **Naming**

- For global functions, use camelCase.
- For global variables, use UPPERCASE_SNAKE_CASE.
- For classes, use PascalCase.
- For classes methods and variables, use snake_case.

Variables/functions names should be clear. Anyone reading the code later should know what the variable/function is for. Avoid generic names such as `data`, `var1`, `tmp`, `flag`, etc.

For clarity as well, avoid abbreviations, single-letter names, and acronyms, in both texts and variables/functions names:
- `card_stats` -> `card_statistics`
- `site_config` -> `site_configurations`
- `param1` -> `parameter1`
- `dsp` -> `database_server_password`
- `k, v` -> `key, value`

## **Spacing**

- Variable assignment:
    `a = 5`
- Function parameters:
    `a(b, c, d)`
- Named parameters:
    `a(b=c, d=e)`
- Dictionary / objects:
    ```python
    a = {
        'b': c,
        'd': 'e',
    }
    ```
    *Note the trailing comma on the last element.*
- One-line dictionary / objects:
    `a = { 'b': c, 'd': 'e' }`

## **Commenting**

- Python:
    ```python
    ############################################################
    # Name of the section

    some_code()

    # Smaller section

    some_code() # a comment
    ```

- Javascript:
    ```javascript
    // *****************************************
    // Name of the section

    some_code()

    // Smaller section

    some_code() // a comment
    ```

- LESS/CSS:
    ```less
    /******************************************/
    /* Name of the section */

    some_code()

    /* Smaller section */

    some_code() /* a comment */

    ```

## **MagiCollection comments**

For each model in `${PROJECT}/models.py`:
- Title before the class
- `collection_name` as the first line
- `owner` as the 2nd line
- followed by a new line
- Fields (can be separated in sections with titles when relevant)
- Fields order should match order in which they'll be displayed in the item view
- Fields that come with options (example: `i_rarity` comes with option `RARITY_CHOICES`) should have their options right before or right after  the field, with no new line between.

- Internal fields should show up at the end of all other fields)-After the fields:
  - Cache fields, if any
  - 

```python
############################################################
# Idol

class Idol(MagiModel):
    

# Python

## Order of imports

1. Standard libraries
2. Installed libraries (installed by requirements.txt)
3. Django imports
4. MagiCircles imports
5. Project imports

Within each section, sort alphabetically.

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

## Models

### Override unicode in models

MagiModel already has a `__unicode__` method, but since it's used extensively, it's highly recommended to override it and not rely on its default value.

For SEO purposes, try to localize it if you can. See [[Translate fields values in multiple languages]].

```python
class Card(MagiModel):
    name = models.CharField(_('Name'), max_length=100)
    NAMES_CHOICES = TRANSLATION_LANGUAGES
    d_names = models.TextField(_('Name'), null=True)

    def __unicode__(self):
      return self.t_name
```

  If you want to use an internal cache (see ⎡[[Use an internal cache for foreign keys in models]]⎦) in your unicode function, only do it when the object has actually been created, like so:

```python
def __unicode__(self):
    if self.id:
        return u'{name} - {rarity}'.format(name=self.cached_idol.name, rarity=self.rarity)
    return u'{rarity}'.format(rarity=self.rarity)
```

### Optimize queries

##### Add db indexes

Checklist:

- [ ] Default ordering for each collection
- [ ] `fields_prefetched_together`, `fields_preselected`, `fields_prefetched`
- [ ] Presets

Don't add indexes to item and owner under collectibles.

##### N+1

A common problem in programming is the N+1 problem.

Let's say you retrieve the list of cards:

`cards = models.Card.objects.all()`

For each card you want to display the id, rarity and idol id:

```python
for card in cards:
    print card.id
    print card.rarity
    print card.idol_id
```

In this case, one SQL query will be performed:

`SELECT * FROM cards`

But let's say you want to display the name of the idol instead of the id:

```python
for card in cards:
    print card.id
    print card.rarity
    print card.idol.name
```

Code looks pretty short and innocent, right?

Well, in reality, it will only see that you need to retrieve the idol details after it did the first query, so in the end, you will have as many queries as you have cards (!!!):

```sql
SELECT * FROM cards
SELECT * FROM idols WHERE id=12
SELECT * FROM idols WHERE id=4
SELECT * FROM idols WHERE id=1
SELECT * FROM idols WHERE id=8
SELECT * FROM idols WHERE id=12
SELECT * FROM idols WHERE id=4
SELECT * FROM idols WHERE id=1
...
```

This can have a huge impact on loading time and server load.

To detect it, log queries and errors (see [[Local setup]], "Log queries or errors" section) and browse your local website. Check the queries printed to see if there is an N+1 issue.

To fix N+1 issues, we have 2 solutions:

- 1st solution: Make a JOIN request to retrieve the idol details as well:

  ```python
  cards = models.Card.objects.all().select_related('idol')
  ```

  The query will then look like this:

  ```sql
  SELECT card.*, idol.* FROM card JOIN idol WHERE card.idol_id=idol.id
  ```

  The query will then be significantly slower than the original query, but still way faster than the addition of all the queries.

  This is recommended for pages that are less popular, such as list of idols or events.

- 2nd solution: Add a cache within the model

  This is recommended for pages that have a very high traffic such as cards page.

  See [[Use an internal cache for foreign keys in models]].

### Create utility functions in models

It's very likely that you'll need to do something to the fields of your models, and you won't be using most of them as they are stored in the database. In that case, it's recommended to add properties to your model classes.

Example:
- Instead of:
  ```python
  today = datetime.date.today()
  idols = models.Idol.objects.all()
  for idol in idols:
      idol.age = today.year - idol.birthdate.year - ((today.month, today.day) < (idol.birthdate.month, idol.birthdate.day))
  ```
- Do:
  ```python
  class Idol(MagiModel):
      ...
      birthdate = models.DateField(_('Birthdate'))

      @property
      def age(self):
          return today.year - self.birthdate.year - ((today.month, today.day) < (self.birthdate.month, self.birthdate.day))
  ```
  ```html
  {% for idol in idols %}
  <div>{{ idol.age }}</div>
  {% endfor %}
  ```

# **Commit messages**

Use the following emojis at the beginning of your commit messages:

- :file_cabinet: After pulling and before restarting, need to run “python manage.py migrate“

- :art: Assets have been updated (images, javascript, etc) so:
    - in dev env: pull the static files repository
    - in prod: S3 assets bucket needs to be updated

- :wrench: Extra manual work needs to be done after pulling (manual migration of some data, …). Details of which should be in commit message.

- :gear: After pulling and before restarting, need to run “python manage.py generate_settings”

- :globe_with_meridians: Translations need to be updated (new terms, modified terms, deleted terms)

- 💔 (For MagiCircles itself or libraries) Backwards incompatible API changes, ie any project that depend on this project will need to either make changes to match the new API or stick to the previous release.

# → Next: [[Contribute to MagiCircles]]