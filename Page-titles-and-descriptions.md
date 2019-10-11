*↑ Parent: [[Advanced tutorials]]*

*← Previous: [[Translations]]*

All [[Views]] and [[Single pages]] will have:

- an `<h1>` title element shown at the top
    ![](https://i.imgur.com/y9RB75y.png)

- a page title in `<title>` (you can see it when you put your mouse over the tab in your browser)
    ![](https://i.imgur.com/2UlYSsh.png)

These titles can have prefixes that correspond to their parent pages.

# Defaults

## [[Views]]

By default, all title prefixes will start with a prefix that corresponds to which list the link is in the navbar. For example, if `UserCollection.navbar_link_list` is set to `community`, then the title will look like this:

![](https://i.imgur.com/54vMJzF.png)

For [[List view|MagiCollection settings in List view]], when a [[preset|MagiFiltersForm]] or an [[Alt views]] is specified, they'll show up as prefixes:

![](https://i.imgur.com/NPuaHp0.png)

For [[Item view|MagiCollection settings in Item view]] and [[Add view|MagiCollection settings in Add view]], the prefix will also be a link to the list view:

![](https://i.imgur.com/200TIbA.png)

Finally, for [[Edit view|MagiCollection settings in Edit view]], the prefix will include a link to the list view and a link to the edited item:

![](https://i.imgur.com/FlPcDME.png)

## [[Single pages]]

By default, the h1 title uses the `verbose_name`, `icon` and `image` specified when you created the page.

By default, the title prefixes correspond to which list the link is in the navbar. For example, if `navbar_link_list` of `about` is set to `more`, then the title will look like this:

![](https://i.imgur.com/QJaY0X5.png)

# Make the title bigger or smaller

Set `show_title` to True to get a big, centered title.
Set `show_title` to False to get a small title at the top, after the prefixes.

`show_title` can be changed in your [[Views]] settings, per view. For [[Single pages]], it's one of the keys when you configure your page.

It's also possible to hide the title completely by setting `show_small_title` to False. This is not recommended, as search engine look for titles on the page for SEO.

# Customize

Of course, it's possible to customize the titles and prefixes for both [[Views]] and [[Single pages]].

#### h1

h1 is a dict with:

| Key | Description | Default |
|-----|-------------|---------|
| `title` | The title of the page | `page_title` in context |
| `icon` | [[Flaticon]] displayed next to the title | None |
| `image` | Image displayed next to the title | None |
| `classes` | CSS classes to add to the title `h1` element | [] |
| `attributes` | HTML attributes to add to the title `h1` element | {} |
| `image_size` | Height of the `image` | 39px |

#### Title prefixes

Title prefixes is a list of dict with:

| Key | Description | Default |
|-----|-------------|---------|
| `title` | The title of the prefix | Required |
| `url` | The URL to which the link points | Required |
| `include_in_title` | Should this prefix appear in the `<title>` element of the page? (What you see when you put your mouse over the tab in your browser) | True |

## [[Views]]

In [[Views]], you can change the title and prefixes by overriding `get_h1_title` in your view.

See documentation for each type of view to see the signature of the method to override: 

- [[List view|MagiCollection settings in List view]]
- [[Item view|MagiCollection settings in Item view]]
- [[Add view|MagiCollection settings in Add view]]
- [[Edit view|MagiCollection settings in Edit view]]

They all return title prefixes and an h1 dictionary, as described above.

The prefixes for all views is retrieved via `get_title_prefixes` in [[MagiCollection settings]], which can be overridden.

The parent prefix (= link to list view) for item and edit views is retrieved via `get_parent_prefix` in [[MagiCollection settings]], which can be overridden.

Regarding the page title that shows up in `<title>`, you can change it by overriding `get_page_title` in each view. The signature is also different per view, make sure you check the documentations listed above for each view.

## [[Single pages]]

For single pages, the title prefixes, h1 and page title are already in the context. To change them, you can call these utility functions:

`${PROJECT}/views.py`:
```python
from magi.utils import h1ToContext, pageTitleFromPrefixes

def some_view(request, context):
    # Change the h1 icon
    h1ToContext({
        'icon': 'heart',
    })
    # Add a prefix
    context['title_prefixes'].append({
        'url': '/about/',
         'verbose_name': _('About'),
    })
    # Change the <title> page title
    context['page_title'] = pageTitleFromPrefixes(context['title_prefixes'], context['page_title'])
```

If you're not using the `boilerplate` for your page, you'll probably want to call `getNavbarPrefix` in `utils` as well.

# → Next: [[Allow your staff team to change configurations]]