*↑ Parent: [[Advanced tutorials]]*

*← Previous: [[Page titles and descriptions]]*

Users can be in groups. These groups correspond to roles in the teams who make the websites work. Some roles give "staff" title, some just give the "contributors" title.

You can learn more about the standard list of roles/groups in [the Circles user doc](https://github.com/MagiCircles/Circles/wiki/Roles).

## Default groups

By default, MagiCircles already has a list of groups that are fully configures for you.

You can print them like so:

```python
from magi.default_settings import DEFAULT_GROUPS
from pprint import pprint
pprint(DEFAULT_GROUPS)
```

## Add your own group

You can add your own group or customize existing groups by copying and modifying the default list of groups in your website settings.

`${PROJECT}/settings.py`:
```python
from magi.default_settings import DEFAULT_GROUPS

GROUPS = DEFAULT_GROUPS.copy()

# Add the permission "edit_translation_map" to the group "translator"

GROUPS['translator']['permissions'] += ['edit_translation_map']

# Add a new group "beta_testers"

GROUPS['beta_testers'] = {
    'translation': _('Beta testers'),
    'description': 'Our beta testers have access to secret features before everyone else and help us identify bugs so we can launch the best possible features for you!',
    'requires_staff': False,
    'permissions': ['see_beta_test_pages', 'add_test_comments'],
    'outside_permissions': { 'Beta test Discord': 'https://...' },
    'guide': 'https://...',
}
```

## Permissions

tbd

# → Next: [[Allow your staff team to change configurations]]