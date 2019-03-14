*↑ Parent: [[References]]*

*← Previous: [[MagiFiltersForm settings]]*

For each page, you may specify the following settings:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| ajax | Is this page only available in AJAX? (URL starts with `ajax/`) | False | |
| custom | Is the function for this view in your project (True) or already in MagiCircles (about, settings, etc)? (False) | True | |
| icon | String name of a [[flaticon]] that illustrates the page (used in navbar) | None | 'about' |
| image | Path to image that illustrates the page (used in navbar) | None | 'statistics.png' |
| navbar_link | Should a link to the list view of this collection appear in the nav bar? | True | True |
| navbar_link_list | Name of the nav bar list in which the link is going to appear (See [[Configuring the navbar]]) | None | 'more' |
| new_tab | Should the link in the navbar open to a new tab? (`target=_blank`) | False | |
| redirect | Single redirect to the provided URL, without using a view | None | "https://google.com/" |
| title | Localized title of the page (used in navbar and HTML page title) | *required* (except when ajax=True, then None) | _('Statistics') |
| url_variables | List of tuples (name of the variable, regexp to match the variable in the URL, function that takes a context and returns the value that should be displayed in the navbar - optional when navbar_link = False) | [] | [('pk', '\d+', lambda context: context['request'].user.id)] |

Your HTML page needs to inherit from one of the base templates. The full details of the blocks and variables for each templates are in the [[Templates Utils]] documentation.

The global context contains values you may be interested in using. Its content is currently undocumented, but you can print its content to see what you can use in it.

# ℹ︎ See also: [[Single pages]]

# → Next: [[Utils]]