*↑ Parent: [[References]]*

*← Previous: [[MagiFiltersForm settings]]*

For each page, you may specify the following settings:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| `title` | Localized title of the page (used in navbar and HTML page title) | *required* (except when ajax=True, then None) | _('Statistics') |
| `url_variables` | List of tuples (name of the variable, regexp to match the variable in the URL, function that takes a context and returns the | icon | String name of a [[flaticon]] that illustrates the page (used in navbar) | None | 'about' |
| `image` | Path to image that illustrates the page (used in navbar) | None | 'statistics.png' |
| `larger_image` | When `image` exists, will display it slightly larger than icons and other images | False | |
| `navbar_link` | Should a link to the list view of this collection appear in the nav bar? | True | True |
| `navbar_link_list` | Name of the nav bar list in which the link is going to appear (See [[Configuring the navbar]]) | None | 'more' |
| `new_tab` | Should the link in the navbar open to a new tab? (`target=_blank`) | False | |
| `redirect` | Single redirect to the provided URL, without using a view | None | "https://google.com/" |
| `ajax` | Is this page only available in AJAX? (URL starts with `ajax/`) | False | |
| `logout_required`, `authentication_required`, `staff_required`, `prelaunch_staff_required`, `permissions_required`, `one_of_permissions_required` | See [[Roles and permissions]] | | |
| `custom` | Is the function for this view in your project (True) or already in MagiCircles (about, settings, etc)? (False) | True | |
value that should be displayed in the navbar - optional when navbar_link = False) | [] | [('pk', '\d+', lambda context: context['request'].user.id)] |
| `boilerplate` | Set to False if you want to get the context and call `render` yourself, for full control over the view's logic. Permissions will still be checked. | True | |

### When boilerplate is enabled (default)

The following settings can be specified:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| `as_json` | If the page is expected to return a JSON value | False | |
| `as_form` | This entire page is a form or a list of forms. Template is not required in that case. | False | |
| `as_sidebar` | Will split the page into content + sidebar. Requires another template to exist in `include/{name}_sidebar.html` or the template name can be specified in `sidebar_template` (still needs to be `include/`) | False | |
| `sidebar_template` | When `as_sidebar` is True, template filename for the sidebar. | `{name}_sidebar` | 'something' |
| `template` | Name of the HTML template of the page, in `${PROJECT}/templates/pages/`. Not available when `as_form` or `as_json` is True. | name of the page | 'about' | as_form | Use form base template | False | |
| `full_template` | If the template path is different from `pages/{name}.html`, you can provide the full path here | False | `'other_pages/nice_page.html'` |
| `comments_enabled` | Should a comment section appear at the end of the page? Not available when `as_form` or `as_json` is True. | False | |
| `show_title` | Should a large title be shown at the top of the page? (by default a small title is shown at the top of the page) | False | |
| `show_small_title` | Should a title be shown at the top of the page at all? It's not recommended to hide it. | True | |
| `share_image` | Image used in share | None | 'screenshots/cards.png' |
| `page_description` | Description of the content of the page | None | 'List of all the cards with their descriptions.' |
| `js_files` | Javascript files to load. Without `.js` extension. | `[]` | `['something']` |
| `ajax_callback` | String name of a Javascript function to call when the view loaded. | None | `'loadStatistics'` |

### When boilerplate is disabled:

- Your HTML page needs to inherit from one of the base templates. The full details of the blocks and variables for each templates are in the [[Templates Utils]] documentation.

- The global context contains values you may be interested in using. Its content is currently undocumented, but you can print its content to see what you can use in it.

# ℹ︎ See also: [[Single pages]]

# → Next: [[Utils]]