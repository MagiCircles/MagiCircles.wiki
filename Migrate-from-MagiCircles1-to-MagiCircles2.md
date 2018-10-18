*↑ Parent: [[More]]*

*← Previous: [[Contribute to MagiCircles]]*

1. **Update MagiCircles2**

    Change your `requirements.txt` to use MagiCircles2 branch (stop using release for MagiCircles1 if you were):
    ```txt
    git+https://github.com/SchoolIdolTomodachi/MagiCircles.git
    ```
    Update requirements:
    ```shell
    pip install -r requirements.txt --upgrade
    ```

    DO NOT PERFORM MIGRATIONS AT THIS POINT!

1. **Rename your SQL tables from web to magi**

    ```sql
    UPDATE django_content_type SET app_label='magi' WHERE app_label='web';
    UPDATE django_migrations SET app='magi' WHERE app='web';
    ALTER TABLE web_activity RENAME TO magi_activity;
    ALTER TABLE web_activity_likes RENAME TO magi_activity_likes;
    ALTER TABLE web_badge RENAME TO magi_badge;
    ALTER TABLE web_donationmonth RENAME TO magi_donationmonth;
    ALTER TABLE web_notification RENAME TO magi_notification;
    ALTER TABLE web_report RENAME TO magi_report;
    ALTER TABLE web_report_images RENAME TO magi_report_images;
    ALTER TABLE web_userimage RENAME TO magi_userimage;
    ALTER TABLE web_userlink RENAME TO magi_userlink;
    ALTER TABLE web_userpreferences RENAME TO magi_userpreferences;
    ALTER TABLE web_userpreferences_following RENAME TO magi_userpreferences_following;
    ```

1. **Rename web to magi in your code**

    Python imports:
    ```python
    from web import forms
    from web import models as web_models
    from web.magicollections import MagiCollection
    ```
    should be:
    ```python
    from magi import forms
    from magi import models as magi_models
    from magi.magicollections import MagiCollection
    ```

    In `${PROJECT}_project/settings.py`:
    ```
    INSTALLED_APPS = (
        ...
        'web',
    )

    AUTHENTICATION_BACKENDS = ('web.backends.AuthenticationBackend',)

    ...
    ```
    should be:
    ```
    INSTALLED_APPS = (
        ...
        'magi',
    )

    AUTHENTICATION_BACKENDS = ('magi.backends.AuthenticationBackend',)

    ...
    ```

    If you have manual SQL queries or partial queries in your code, you'll need to update the table names as well:

    ```python
    def get_queryset(self, queryset, parameters, request):
        if request.user.is_authenticated():
            queryset = queryset.extra(select={
                'followed': 'SELECT COUNT(*) FROM web_userpreferences_following WHERE userpreferences_id = {} AND user_id = auth_user.id'.format(request.user.preferences.id),
            })
    ```
    should be:
    ```python
    def get_queryset(self, queryset, parameters, request):
        if request.user.is_authenticated():
            queryset = queryset.extra(select={
                'followed': 'SELECT COUNT(*) FROM magi_userpreferences_following WHERE userpreferences_id = {} AND user_id = auth_user.id'.format(request.user.preferences.id),
            })
    ```

    If your code base is quite big, you may want to replace it automatically:

    ```shell
    find ${PROJECT}/ -type f -name '*.py' -exec sed -i 's/web\./magi\./g;s/from web/from magi/g;s#web/#magi/#g;'"s/'web'/'magi'/g;"'s/web_tags/magi_tags/g;' \{\} \;
    find ${PROJECT}/templates/ -type f -name '*.html' -exec sed -i 's/web\./magi\./g;s/from web/from magi/g;s#web/#magi/#g;'"s/'web'/'magi'/g;"'s/web_tags/magi_tags/g;' \{\} \;
    ```

1. **Add the new required settings in `${PROJECT}_project/settings.py`**

    ```python
    MIDDLEWARE_CLASSES = (
        ...
        'magi.middleware.languageFromPreferences.LanguageFromPreferenceMiddleWare',
    )

    FAVORITE_CHARACTERS = []

    MAX_WIDTH = 1200
    MAX_HEIGHT = 1200
    MIN_WIDTH = 300
    MIN_HEIGHT = 300
    ```
1. **Use the new settings available to configure your website**

    Many new features have been added in your website settings, so it's recommended to use them instead of whatever you manually implemented in the past to achieve the same behavior.

    - `LAUNCH_DATE`
    - `NAVBAR_ORDERING`
    - `ONLY_SHOW_SAME_LANGUAGE_ACTIVITY_BY_DEFAULT`
    - `ONLY_SHOW_SAME_LANGUAGE_ACTIVITY_BY_DEFAULT_FOR_LANGUAGES`
    - `PRELAUNCH_ENABLED_PAGES`
    - `PROFILE_TABS`
    - `SITE_LOGO_PER_LANGUAGE`
    - `SITE_LOGO`
    - Note: `SITE_LOGO` has been renamed to `SITE_NAV_LOGO` and `SITE_LOGO` now corresponds to the logo on the homepage

1. **Make your models inherit from MagiModel**

    See ⎡[[MagiModel]]⎦ documentation.

    - Add `collection_name` before your model's fields
    - If your model uses `account` to determine the owner, make it inherit from `AccountAsOwnerModel`

1. **Remove ENABLED_COLLECTIONS dictionary and configure your collections with MagiCollection objects**

    Previously in `${PROJECT}/settings.py`:
    ```python
    ENABLED_COLLECTIONS['card'] = {
        'queryset': models.Card.objects.all(),
        'list': {
            'default_ordering': '-release_date',
        },
    }
    ```
    should be in `${PROJECT}/magicollections.py`:
    ```python
    class CardCollection(MagiCollection):
        queryset = models.Card.objects.all()

        class ListView(MagiCollection.ListView):
            default_ordering = '-release_date'
    ```

    If your dictionary was referring to functions defined somewhere else, it's now recommended to have the full function inside the collection object.

1. **Use the new settings available in MagiCollections and views**

    Many new features have been added in MagiCollection objects, so it's recommended to use them instead of whatever you manually implemented in the past to achieve the same behavior.

    New settings in collection:
    - `types`, `form_class` and `multipart` can be set for the whole collection in addition to per view
    - `navbar_link_title`, `navbar_link_list_divider_before`, `navbar_link_list_divider_after`
    - `reportable`, `report_edit_templates`, `report_delete_templates`, `report_allow_edit`, `report_allow_edit`
    - `filter_cuteform`
    - `collectible`
    - New overridable methods: `get_queryset`, `to_fields`

    New settings in views:
    - All views: `ajax_callback`, `check_owner_permissions`, `check_permissions`, `enabled`, `get_queryset`, `logout_required`, `multipart`, `owner_only`, `shortcut_urls`
        - Note: `filter_queryset` is now called `get_queryset` and should be used for semantically different operations. Filtering should be done using `MagiFiltersForm`.
        - Note: `types` is not in the collection itself and not per view.
    - List View: `filter_cuteform`, `hide_sidebar`, `item_template`, `show_edit_button`, `show_relevant_fields_on_ordering`, `item_padding`, `display_style`, `display_style_table_fields`, `alt_views`, `table_fields_headers`, `table_fields_headers_sections`, `ordering_fields`, `table_fields`
    - Item View: `show_edit_button`, `top_illustration`, `get_item`, `reverse_url`, `item_padding`
    - Add View: `filter_cuteform`, `max_per_user_per_hour`, `max_per_user_per_day`, `max_per_user`
    - Edit View: `form_class`, `get_item`

1. **Specify your template for accounts in profile**

    MagiCircles now provides a default template for accounts in profile. If you would like to keep the one you made
    and not use the default one, specify it in your UserCollection ItemView:

    ```python
    from magi.magicollections import UserCollection as _UserCollection

    class UserCollection(_UserCollection):
        class ItemView(_UserCollection.ItemView):
            accounts_template = 'accountsForProfile'
    ```

1. **Fix ON_USER_EDITED and ON_PREFERENCES_EDITED**

    Both used to take `request` as a parameter and now take the user that has been updated.

    In addition, if for some reasons you were calling these 2 functions youself, you should now also call `models.onPreferencesEdited` or `models.onUserEdited` right before.

1. **Specify your templates for List views or Item views, or use the default one**

    MagiCircles2 now comes with default templates for List views and Item views. If you don't specify `template` in Item view and `item_template` in List view, the default templates will be used.

    If you want to use the default templates because they suit your needs, don't provide `template` and `item_template` in your views settings.

    If you want to use your own templates:

    ```python
    from magi.utils import custom_item_template

    class IdolCollection(MagiCollection):
        ...
        class ListView(MagiCollection.ListView):
            item_template = custom_item_template
    ```

    This will use the standard name for template, which is the collection name + "Item". For example: `idolItem`.
    It will now load your template file in `${PROJECT}/templates/items/idolItem.html`.

    Though it's recommended to use the standard name for your custom templates, you may use your own template name:

    ```python
    class IdolCollection(MagiCollection):
        ...
        class ListView(MagiCollection.ListView):
            item_template = 'idolDetails'
    ```

    In that case, it will load the template file in `${PROJECT}/templates/items/idolDetails.html`.

    If you already had a custom template called `default`, you'll need to rename it.

1. **Make your forms inherit from MagiForm or MagiFiltersForm**

    See ⎡[[MagiForm]]⎦ and ⎡[[MagiFiltersForm]]⎦ documentations.

    Do not use `get_queryset` (previously `filter_queryset`) to filter the result of the filters side bar. Instead, use [[MagiFiltersForm]].

    Do not use `before_save` and `after_save` if possible, and prefer customizing your [[MagiForm]].

    If you used to manually call TinyPNG for your images, you may now remove this code since MagiForm will do it for you.

1. **Remove any useless form**

    MagiCircles2 now comes with a `form_class` provided by default. You may want to remove your own custom forms if the default one works for you.

1. **Use sentences helpers in MagiModel**

    Search for all the places where you created a sentence regarding an action by concatenating 2 words and replace that with the sentence helper.

    Example:
    ```html
    <a href="{{ card.item_url }}">{% trans 'Open' %} {% trans 'Card' %}</a>
    ```
    should be:
    ```html
    <a href="{{ card.item_url }}">{{ card.open_sentence }}}</a>
    ```

    See all sentences helpers in ⎡[[MagiModel]]⎦ and ⎡[[MagiModel utils]]⎦.

    ```
    emacs `gs "'Open'" | \grep -v bower | \grep -v locale | \grep -v collected`
    emacs `gs "'Edit'" | \grep -v bower | \grep -v locale | \grep -v collected`
    emacs `gs "verb" | \grep -v bower | \grep -v locale | \grep -v collected`
    emacs `gs "'Delete'" | \grep -v bower | \grep -v locale | \grep -v collected`
    emacs `gs "'Report'" | \grep -v bower | \grep -v locale | \grep -v collected`
    emacs `gs "'Add'" | \grep -v bower | \grep -v locale | \grep -v collected`
    ```

    Some languages don't have the same order of words for these sentences, so it is not recommended to concatenate words.
    It also applies to any other sentences you created like that.

    See ⎡[[Don't concatenate translated strings]]⎦.


1. **Use links helpers in MagiModel**

    If you manually created links to an item or item pages, you may want to use the new helpers.

    Example:
    ```html
    <a href="/cards/{{ card.id }}">...</a>
    ```
    should be:
    ```html
    <a href="{{ card.item_url }}">...</a>
    ```

    See all links helpers in ⎡[[MagiModel]]⎦ and ⎡[[MagiModel utils]]⎦.

    ```
    emacs `gs "/card" | \grep -v bower | \grep -v locale | \grep -v collected`
    emacs `gs "/edit" | \grep -v bower | \grep -v locale | \grep -v collected`
    emacs `gs "/add/" | \grep -v bower | \grep -v locale | \grep -v collected`
    emacs `gs "RAW_CONTEXT\[\'magi" | \grep -v bower | \grep -v locale | \grep -v collected`
    ```
1. **Localize text representations of MagiModel instances**

    MagiCircles1 recommended to keep only one way to represent an item, but MagiCircles2 encourages localization for SEO purposes.

    Example:
    ```python
    class Idol(MagiModel):
        ...
        def __unicode__(self):
            return self.name
    ```
    should be:
    ```python
    from django.utils.translation import get_language

    class Idol(MagiModel):
        ...
        def __unicode__(self):
            return self.japanese_name if get_language == 'ja' else self.name
    ```

1. **Add more supported languages**

     Many new languages got added since MagiCircles1. Take a look at [our collaborative translation tool](https://poeditor.com/join/project/h6kGEpdnmM) to pick languages you might be interested in.

1. **Migrate**

    Once you're done updating, you will need to perform the databases migrations for the new models in MagiCircles2.

    ```shell
    python manage.py migrate
    ```

# ↓ Content

- [[Migrating an existing Django model]]

# → Next: [[Production Environment]]