*↑ Parent: [[MagiModel utils]]*

*← Previous: [[MagiModel images]]*

You have to provide the model class that corresponds to an account (see [Start a new website](#start-a-new-website)):

```python
   from magi.abstract_models import BaseAccount

   class Account(BaseAccount):
       class Meta:
           pass
```

By using `BaseAccount` and the default `AccountCollection` classes, MagiCircles will provide default templates and default behavior.

Some fields are not in `BaseAccount`, but if you add them in your `Account` model, templates and logic will know how to handle expected behavior:

| Expected field name | Recommended field type | Behavior |
|---------------------|------------------------|----------|
| `friend_id` | models.PositiveIntegerField(_('Friend ID'), null=True) | Displayed on the account details both on leaderboard and profile. |
| `show_friend_id` | models.BooleanField(_('Should your friend ID be visible to other players?'), default=True) | Will show/hide friend id displayed on the account details both on leaderboard, profile, and profile account tab "about". |
| `center` | models.ForeignKey('CollectibleCard', verbose_name=_('Center'), related_name='center_of_account', null=True, on_delete=models.SET_NULL) | Will select_related on profile only (not leaderboard) and display the center instead of the avatar on profile page accounts. <ul><li>`.image` is required</li><li>`.color` will be used as a class `panel-`, otherwise css color in preferences</li><li>`.art` will be used as an image background instead of side small image if present.</li></ul> |
| `screenshot` | models.ImageField(_('Screenshot'), help_text=_('In-game profile screenshot'), upload_to=uploadItem('account_screenshot'), null=True) | Used for self service verifications. Becomes required when user tries to jump 10+ levels and level is > 200. |

Note that even though you need the exact same field name, you can give it a label of your choice to have a display name that matches your needs.

If you want to personalize the templates and behavior of the default accounts, you can override variables and methods in both `Account` model and `AccountCollection` class.

Note that you can't remove any model field in `BaseAccount`. If you don't want to use one, just delete it from the fields in the form so it never gets populated.

# → Next: [[Save choices values as integer rather than strings]]