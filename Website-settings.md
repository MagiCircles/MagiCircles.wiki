*← Previous: [[Default pages]]*

Your settings file is located in `${PROJECT}/settings.py`.

Required settings:

| Setting | About |
|---------|-------|
| ACCOUNT_MODEL | Your custom model to handle game accounts (`models.Account`). It's highly recommended to make it inherit from `magi.abstract_models.BaseAccount`. |
| COLOR | The dominant hex color of the website, must be the same than @mainColor in LESS ("#4a86e8") |
| DISQUS_SHORTNAME | Go to [Disqus](https://disqus.com/admin/create/) to create a new website and provide the shortname of your new website here. It will be used to display comment sections under some of your pages or collections. :warning: Make sure you disable adertisments in your disqus website settings! |
| GAME_NAME | Full name of the game that the website is about ("Sample Game") |
| SITE_IMAGE | Path of the image in `${PROJECT}/static/img` folder ("sample.png"). This image is used as the main illustration of the website, shared on social media. It is recommended to avoid transparency in this image.  |
| SITE_NAME | Full name of the website (can be different from `SITE` in django settings) ("Sample Website") |
| SITE_STATIC_URL | Full URL of the static files (images, javascript, uploaded files), differs in production and development, ends with a `/` ("//i.sample.com/") |
| SITE_URL | Full URL of the website, ends with a `/` ("http://sample.com/") |

Optional settings:

| Setting | About | Default value |
|---------|-------|---------------|
| ABOUT_PHOTO | Path of the image in `${PROJECT}/static/img` folder | "engildeby.gif" |
| ACCOUNT_TAB _ORDERING | List of tabs names in the order you would like them to appear for each profile account tabs. Missing tab names in this list will just appear at the end.  | None (order not guaranteed) |
| ACTIVITY_TAGS | List of tuples (raw value, full localizable tag name) for the tags that can be added ao an activity | None |
| BACKGROUNDS | List of dict (keys: id, image, name / optional keys: thumbnail, d_names) for each background that can be set as profiles' backgrounds. If the backgrounds are in the database it's recommended to [[use generated settings]] to save them once in a while. | None |
| BUG_TRACKER _URL | Full URL where people can see issues (doesn't have to be github) | Full URL created from the GITHUB_REPOSITORY value |
| CALL_TO _ACTION | A sentence shown on the default index page to encourage visitors to sign up | _('Join the community!') |
| CONTACT_DISCORD | Contact Discord server invite URL | "https://discord.gg/mehDTsv" |
| CONTACT_EMAIL | Main contact email address | Value in django settings `AWS_SES_RETURN_PATH` |
| CONTACT_FACEBOOK | Contact Facebook username or page | "db0company" |
| CONTACT_REDDIT | Contact reddit username | "db0company" |
| CONTRIBUTE_URL | Full URL of the guide (or README) for developers who would like to contribute | [link](https://github.com/SchoolIdolTomodachi/SchoolIdolAPI/wiki/Contribute) |
| CUSTOM _PREFERENCES _FORM | See [[Custom users preferences and settings]] | |
| DONATE_IMAGE | Path of the image in DONATE_IMAGES_FOLDER | None |
| DONATORS_STATUS _CHOICES | List of tuples (status, full string) for the statuses of donators, statuses must be THANKS, SUPPORTER, LOVER, AMBASSADOR, PRODUCER and DEVOTEE | "Thanks", "Player", "Super Player", "Extreme Player", "Master Player", "Ultimate Player" |
| EMAIL_IMAGE | Path of the image in `${PROJECT}/static/img` folder ("sample.png") that will appear at the beginning of all the emails. | value of SITE_IMAGE |
| EMPTY_IMAGE | Path of the image for empty values in cute form in `${PROJECT}/static/img` folder | "empty.png" |
| ENABLED_NAVBAR _LISTS | See ⎡[[Configuring the navbar]]⎦ | |
| ENABLED_PAGES | See ⎡[[Single pages]]⎦ | |
| EXTRA _PREFERENCES | See [[Custom users preferences and settings]] | |
| FAVORITE _CHARACTERS | List of tuples (id, full name, image path - must be squared image and full url) for each character that can be set as a favorite on users' profiles, if it's in a database it's recommended to [[use generated settings]] to save them once in a while | None |
| FAVORITE _CHARACTER _NAME | String that will be localized to specify what's a "character". Must contain `{nth}` (example: "{nth} Favorite Idol") | "{nth} Favorite Character" |
| FAVORITE _CHARACTER _TO_URL | A function that will return the URL to get more info about that character. This function takes a link object with value (full name), raw_value (id), image | lambda _: '#' |
| FEEDBACK_FORM | URL of a form used to gather feedback from user. When not specified, it will just link to the bug tracker. | None |
| JAVASCRIPT_COMMONS | Boolean. Will load a file called `commons.js` in your static folder that is expected to contain a function called `customLoadCommons`. That function will be called at the end of the loadCommons function in Javascript. See [[Javascript utils]] ("Commons" section) | None |
| GAME_DESCRIPTION | A long description of the game. Used on the about game page. | None (just shows game image) |
| GAME_URL | A link to the official homepage of the game. Used on the about game page. | None (just shows game image) |
| GET_GLOBAL _CONTEXT | Function that takes a request and return a context, must call `globalContext` in `magi.utils` | None |
| GITHUB_REPOSITORY | Tuple (Username, repository) for the sources of this website, used in about page | ('MagiCircles', 'MagiCircles') |
| GOOD_REPUTATION_THRESHOLD | How many points are needed to have what's considered a good reputation? Used for example to allow or not to send private messages. | 10 |
| GOOGLE_ANALYTICS | Tracking number for Google Analytics | 'UA-67529921-1' |
| HASHTAGS | List of hashtags when sharing on Twitter + used as keywords for the page (without `#`) | [] |
| HELP_WIKI | Tuple (Username, repository) for the GitHub wiki pages to display the help pages | ('MagiCircles', 'MagiCircles') |
| HOMEPAGE _ART_POSITION | See ⎡[[Background illustrations]]⎦  | |
| HOMEPAGE _ARTS | See ⎡[[Background illustrations]]⎦  | |
| HOMEPAGE _BACKGROUND | See ⎡[[Background illustrations]]⎦  | |
| JAVASCRIPT _TRANSLATED _TERMS | Terms used in `gettext` function in Javascript, must contain `DEFAULT_JAVASCRIPT _TRANSLATED_TERMS` in `magi.default_settings` | None |
| LANGUAGES_CANT _SPEAK_ENGLISH | While English is prominent in many countries and it's not rare to see English text, it can be surprising and feel out of place to see English content in other countries. To avoid showing English content to users that use a language that makes them likely uneasy with English text, a list of languages can be provided in `LANGUAGES _CANT_SPEAK_ENGLISH`. For these, content will be hidden when no translations are available, such as for translated fields, wiki and help pages and links to help pages. It's encouraged to check if the current language is in this list whenever displaying content in English in your own views. | `['ja', 'zh-hans', 'zh-hant', 'kr']` |
| LATEST_NEWS | A list of dictionaries that should contain image, title, url and may contain hide_title, used if you keep the default index page to show a carousel. Recommended to get this from generated settings ([[Use generated settings]]). | None |
| LAUNCH_DATE | If you want to tease your community before officially opening the website, or just let your staff team test it, you can set a launch date. It will make all the pages and collections only available to staff and make the homepage a countdown before the website opens. Example: `import datetime, pytz datetime.datetime(2017, 04, 9, 12, 0, 0, tzinfo=pytz.UTC)` | None |
| MAX_LEVEL_BEFORE _SCREENSHOT_REQUIRED | See [[BaseAccount model]] | 200 | |
| MAX_LEVEL_UP_STEP _BEFORE_SCREENSHOT _REQUIRED | See [[BaseAccount model]] | 10 | |
| NAVBAR_ORDERING | List of collection or page names in the order you would like them to appear in the nav bar. Missing collection or page name in this list will just appear at the end.  | None (order not guaranteed) |
| ONLY_SHOW_SAME _LANGUAGE_ACTIVITY _BY_DEFAULT _FOR_LANGUAGES  | You may use this instead of `ONLY_SHOW_SAME_LANGUAGE _ACTIVITY_BY_DEFAULT` to specify per language | ['ja', 'zh-hans', 'kr'] |
| ONLY_SHOW_SAME _LANGUAGE_ACTIVITY _BY_DEFAULT | If set to `True`, uers will only see the activities in their language (regardless of authentication), otherwise, they'll see all activities in all languages. Note that users can override this behavior in their settings. | False |
| ON_PREFERENCES _EDITED | Callback after a user's preferences have been changed, takes user instance (contains updated user.preferences). If you call this yourself, make sure you also call `models.onPreferencesEdited`. | None |
| ON_USER_EDITED | Callback after a user's username or email has been changed, takes user instance. If you call this yourself, make sure you also call `models.onUserEdited`. | None |
| PRELAUNCH _ENABLED_PAGES  | When launch date is set, all the pages in `ENABLED_PAGES` get changed to only be available to staff members, except the pages listed here. | 'login', 'signup', 'prelaunch', 'about', 'about_game', 'changelanguage', 'help' |
| PROFILE _EXTRA_TABS | A dictionary of tab name -> dictionary (name, icon, callback (= js)) to show more tabs on profile (in addition to activities and accounts) | None |
| PROFILE_TABS | Tabs visible in a user's profile page, under the box that contins the avatar, the description and the links. A dictionary with: <ul><li>`name`: localized tab name</li><li>`icon`: String name of a [[flaticon]] that illustrates the tab</li><li>`callback`: optional, name of javasript function to call to get the content of the tab - takes: <ul><li>user_id</li><li>A callback that you must call and give it the HTML tree to display for this tab and an optional other callback to call after it's been displayed</li></ul></li></ul> | accounts, activities and badges. Will be disabled if you disable their respective collection. |
| RANDOM_ART _FOR_CHARACTER | See ⎡[[Background illustrations]]⎦  | |
| SHOW_TOTAL _ACCOUNTS | On profiles, show or hide the total number of accounts before showing the accounts | True |
| SITE _DESCRIPTION | Slogan, catch phrase of the website. May be a callable that doesn't take any argument (`lambda: _('Best database for best game')`) | "The {game name} Database & Community" |
| SITE_LOGO | Path of the image displayed on the homepage. | value of SITE_IMAGE |
| SITE_LOGO_PER _LANGUAGE | The logo displayed on the homepage may need to be different depending on the language. This is a dictionary of language code => path of the image | None |
| SITE_LONG _DESCRIPTION | A long description of what the website does. Used on the about page. May be a callable that doesn't take any argument | A long text |
| SITE_NAV_LOGO | Path of the image displayed instead of the website name in the nav bar | None |
| STATIC_FILES _VERSION | A number or string that you can change when you update the css or js file of your project to force update the cache of your users in production | '1' |
| TOTAL_DONATORS | Total number of donators. You may use magi.tools.totalDonators to save this value in the generated settings ([[Use generated settings]]) | 2 |
| TRANSLATION _HELP_URL | URL with guide or tools to allow people to contribute to the website's translation | [link](https://github.com/SchoolIdolTomodachi/MagiCircles/wiki/Translate-the-website) |
| TWITTER_HANDLE | Official Twitter account of this website | "schoolidolu" |
| USER_COLORS | List of tuples (raw value, full localizable color name, CSS elements name (`btn-xx`, `panel-xx`, ...), hex code of the color) | None |
| USERS_REPUTATION_CALCULATOR | Users have a reputation score based on their actions on the website. This is a lambda that takes a dictionary (keys are the type of action, values are tuples with how many times the user did the action and how many points gotten per action = multiplier), and returns a modified version of that same dictionary, allowing you to change the multipliers or add your own points. It's called whenever reputation gets recalculated (once a day). | None |
| WIKI | Tuple (Username, repository) for the GitHub wiki pages to display the help pages | Value of GITHUB_REPOSITORY |

- Full details of the configuration of the settings in: `magi/settings.py` and `magi/default_settings.py`

# → Next: [[MagiCollection settings]]