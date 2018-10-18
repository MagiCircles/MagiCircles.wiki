*↑ Parent: [[Advanced tutorials]]*

*← Previous: [[Enable and disable existing collections and pages]]*


# Generate the translations terms

You will need to clone all the repositories of all the projects under the Circles family that use MagiCircles. See [list of all repositories](https://github.com/MagiCircles/Circles/wiki).

WIP script to generate all translations

# Add a new language

1. Find the language code from [the list of languages](https://github.com/django/django/blob/master/django/conf/global_settings.py#L52-L140)

2. Update `${PROJECT}_project/settings.py` to add the language, example:

    ```python
    LANGUAGES = (
        ...
        ('tr', _('Turkish')),
    )
    ```

3. Download the flag image from [this list](https://github.com/MagiCircles/MagiCircles/tree/80d4b61c8acec97f3e25c568e1602605871420e1/magi/static/img/language)

4. Upload the flag image to the static repository + S3
     In the static repository, the flag should be in `static/img/language/tr.png` (create the folder if it doesn't exist).

5. Create and commit an empty file for this language:

    ```shell
    NEWLANG='tr'
    mkdir -p $PROJECT/locale/$NEWLANG/LC_MESSAGES/ && touch $PROJECT/locale/$NEWLANG/LC_MESSAGES/django.po
    git add $PROJECT/locale/$NEWLANG/LC_MESSAGES/django.po
    git commit -m "Add new language $NEWLANG"
    git push
    ```

6. Link the file [with POEditor](https://poeditor.com/github/projects?id=67357&language=):

   ![](https://i.imgur.com/Aygu6se.png)

    Make sure you check the box `Also get a .mo file with the same filename on export.`

7. Export the translation from POEditor to GitHub.

8. Pull on your local and test.

# ℹ︎ See also: [[Translate fields values in multiple languages]]
# ℹ︎ See also: [[Coding style]]

# → Next: [[Allow your staff team to change configurations]]