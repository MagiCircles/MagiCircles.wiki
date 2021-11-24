*↑ Parent: [[Advanced tutorials]]*

*← Previous: [[Seasons]]*

Users can be in groups. These groups correspond to roles in the teams who make the websites work. Some roles give "staff" title, some just give the "contributors" title.

You can learn more about the standard list of roles/groups in [the Circles user doc](https://github.com/MagiCircles/Circles/wiki/Roles).

# Default groups

By default, MagiCircles already has a list of groups that are fully configures for you.

You can print them like so:

```python
from magi.default_settings import DEFAULT_GROUPS
from pprint import pprint
pprint(DEFAULT_GROUPS)
```

# Add your own group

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

Outside permissions correspond to the list of permissions that need to be added manually because they're outside of the website, such as granting access to `Tweetdeck`, which is an external tool to tweet on Twitter.

There are outside permissions that should be given to all staffs, regardless of their roles. These are listed under `GLOBAL_OUTSIDE_PERMISSIONS`. You can see the default list of outside permissions like so:

```python
from magi.default_settings import DEFAULT_GLOBAL_OUTSIDE_PERMISSIONS
from pprint import pprint
pprint(DEFAULT_GLOBAL_OUTSIDE_PERMISSIONS)
```

Just like GROUPS, you can extend GLOBAL_OUTSIDE_PERMISSIONS in `${PROJECT}/settings.py`.

# Permissions

A permission is represented by its name as a string. For example, Database maintainers have a permission called `manage_main_items`.

Permissions to access certain parts of the site can be set per collection, per collection view, per page, or checked manually.

## Permissions properties

- The following properties are available to set at collection level, view level or per page:

| Only available for | Name | Type | Only accessible to people who are...| Default |
|--------------------|------|------|-------------------------------------|---------|
| | `authentication_required` | Bool |  Logged in | False except for [[Add view]] and [[Edit view]] |
| | `logout_required` | Bool | Logged out | False |
| | `staff_required` | Bool | In one of the groups that grant "staff" title | False except for [[Add view]] and [[Edit view]] of main items |
| | `permissions_required` | List of strings | In groups that give you access to all these permissions (can be split in different groups) | `[]` (everyone can access) |
| | `one_of_permissions_required` | List of strings | In any group that has at least one of these permissions | `[]` (everyone can access) |
| [[Item view]], [[Edit view]] (can be set at collection level) | `owner_only` | Bool | The owner of this item | [[Item view]]: False, [[Edit view]] of main items: False, [[Edit view]]: True |
| [[Item view]], [[Edit view]] (can be set at collection level) | `owner_or_staff_only` | Bool | Either the owner of this item or anyone in one of the groups that grant "staff" title | False |
| [[Item view]], [[Edit view]] (can be set at collection level) | `owner_only_or_permissions required` | List of strings | Either the owner of this item or in groups that give you access to all these permissions (can be split in different groups) | `[]` |
| [[Item view]], [[Edit view]] (can be set at collection level) | `owner_only_or_one_of_permissions_required` | List of strings | Either the owner of this item or in any group that has at least one of these permissions | `[]` |

`${PROJECT}/magicollections.py`:
```python
class IdolCollection(MainItemCollection):
    one_of_permissions_required = ['see_idols', 'manage_idols']
    class ItemView(MainItemCollection.ItemView):
        staff_required = True
        permissions_required = ['see_idols_details']
```

`${PROJECT}/settings.py`:
```python
ENABLED_PAGES['mini_game'] = {
    ...
    'authentication_required': True,
    'permissions_required': ['play_mini_game'],
}
```

## Permissions methods

- The following methods can also be overriden or provided at collection level, view level or per page:

| Only available for | Name | Description | Parameters | Return value |
|--------------------|------|-------------|------------|--------------|
| | `check_permissions` | Check if the current user has permissions to load this view.<br>For collections and views, it should call its super. For pages, no need to call anything else.<br>By default, will check permissions depending on the views settings (such as `staff_required`, etc.), and either raise `PermissionDenied` or `HttpRedirectException` | request, context | For collections and views: None, should raise exceptions when the user doesn't have permissions<br>For pages: Bool |
| [[Item view]], [[Edit view]] | `check_owner_permissions` | Will be called after getting the item and check if the current user has permissions to load this view<br>By default, will check permissions depending on the view settings (`owner_only`) and either raise `PermissionDenied` or `HttpRedirectException`. | request, context, item | None, should raise exceptions when the user doesn't have permissions |

`${PROJECT}/magicollections.py`:
```python
from django.core.exceptions import PermissionDenied

class TacoCollection(MainItemCollection):
    class ListView(MainItemCollection.ListView):
        def check_permissions(self, request, context):
            # Only accessible on Tuesdays
            if date.today().weekday() != 1:
                raise PermissionDenied()
            super(MainItemCollection.ListView, self).check_permissions(request, context)
```

`${PROJECT}/settings.py`:
```python
ENABLED_PAGES['taco_game'] = {
    'check_permissions': lambda _context: date.today().weekday() == 1,
}
```

## Permissions tools

- Views provide the following methods (not meant to be overriden):

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| has_permissions | Calls `check_permissions` and `check_owner_permissions`, catches exceptions and returns True or False | request, context, item=None | True or False |

## Check permissions manually

The following utility functions are available in `magi.utils` to check permissions.

Parameter `groups` should be the `GROUPS` variable in `magi.settings` (unless specified otherwise).

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| `hasGroup` | Is this user part of this group? | user, group | Bool |
| `hasPermission` | Does this user have this permission? | user, permission | Bool |
| `hasPermissions` | Does this user have all these permissions? (can be split in different groups)| user, permissions | Bool |
| `hasOneOfPermissions` | Does this user have at least one of these permissions | user, permissions | Bool |
| `groupsForAllPermissions` | Returns all the groups sorted by permissions | groups | Dict of string → dict of group name → group |
| `allPermissions` | Returns a list of all the permissions that exist throughout all the groups. If a permission is checked in a view, page, or manually, but is not given to any group, it won't get returned here | groups | List of strings |
| `groupsPerPermission` | Returns the list of groups that have a given permission | groups, permission | Dict of group name → group details |
| `groupsWithPermissions` | Returns the list of groups that have all these permissions | groups, permissions | Dict of group name → group details |
| `groupsWithOneOfPermissions` | Returns the list of groups that have at least one of these permissions | groups, permissions | Dict of group name → group |
| `usersWithGroups` | Queryset of all users who are in the given groups (AND) | queryset, groups (list of group names) | Queryset |
| `usersWithOneOfGroups` | Queryset of all users who are in at least one of the given groups (OR) | queryset, groups (list of group names) | Queryset |
| `usersWithPermission` | Queryset of all users that have this permission | queryset, groups, permission | Queryset |
| `usersWithPermissions` | Queryset of all users that have all these permissions ⚠️ Does not work at the moment ⚠️  | queryset, groups, permissions | Queryset |
| `usersWithOneOfPermissions` | Queryset of all users who have at least one of these permissions | queryset, groups, permissions | Queryset |
| `hasPermissionToMessage` | Is a user allowed to message another user? | from_user, to_user | Bool |

# → Next: [[Allow your staff team to change configurations]]