*↑ Parent: [[Advanced tutorials]]*
*← Previous: [[Page titles and descriptions]]*

## Favorite characters

Users can set their top 3 favorite characters in their profile.

TODO

To set that up, a bunch of settings are available:

| Setting | About | Default value |
|---------|-------|---------------|
| BIRTHDAY_BANNER _HIDE_TITLE | todo | todo |
| BIRTHDAY_TAG | todo |  |
| FAVORITE _CHARACTER _NAME | String that will be localized to specify what's a "character". | "Character" |
| FAVORITE _CHARACTER _TO_URL | A function that will return the URL to get more info about that character. This function takes a link object with value (full name), raw_value (id), image | lambda _: '#' |
| FAVORITE _CHARACTER _TO_URL | Only useful if you don't use `FAVORITE _CHARACTER _MODEL`. Lambda that takes an object that contains `raw_value` (typically an id) and `value` (typically a verbose name) and returns a URL | `#` |
| FAVORITE _CHARACTERS | List of tuples (id, full name, image path - must be squared image and full url) for each character that can be set as a favorite on users' profiles, if it's in a database it's recommended to [[use generated settings]] to save them once in a while | None |
| FAVORITE _CHARACTERS_FILTER |  |  |
| FAVORITE _CHARACTERS_MODEL |  |  |
| OTHER _CHARACTERS_MODELS |  |  |
| RANDOM_ART _FOR_CHARACTER | See ⎡[[Background illustrations]]⎦ | |

TODO lookup "[[Characters]]" to check where this is referenced and what needs to be documented

presetsFromCharacters

# → Next: [[Seasons]]