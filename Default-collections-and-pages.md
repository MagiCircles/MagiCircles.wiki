*↑ Parent: [[References]]*

*← Previous: [[Files tree]]*

Some pages and collections are provided by default.

## Default pages

| URL | Enabled by default | Details |
|-----|--------------------|---------|
| / | No | Index page. Can be used when activities are disabled. |
| /login/ | Yes | Login form, only when users are NOT authenticated. |
| /signup/ | Yes | Signup form, only when users are NOT authenticated. |
| /user/{pk}/{username}/ | Yes | Just an alias to the profile page, will just call `item_view`. Useful to have a link to that view in the navbar. |
| /settings/ | Yes | Allow an authenticated user to edit their profile and preferences. |
| /logout/ | Yes | Will logout the current user and redirect to the homepage. No view. |
| /about/ | Yes | About page with a description of the website, the owners, the staff members and credits. |
| /prelaunch/ | Yes | Useful page when `LAUNCH_DATE` is provided in settings. Will display a countdown. |
| /map/ | Yes | A world map of all the users who provided their location. |
| /help/ | Yes | The homepage of the help pages of the website, with FAQ and guides. |
| /help/{wiki_url}/ | Yes | A specific page in the help pages. |
| /wiki/ | No | The homepage of the wiki of the website, with FAQ and guides. |
| /wiki/{wiki_url}/ | No | A specific page in the wiki. |
| /twitter_avatar/{twitter}/ | Yes | A handy URL that will redirect to the Twitter avatar URL. |

Ajax:

| URL | Enabled by default | Details |
|-----|--------------------|---------|
| /ajax/about/ | Yes | Ajax version of the about page, see above. |
| /ajax/about_game/ | Yes | An illustration and a short description of the game. Opens as a popup from a link on the homepage when users are not authenticated. |
| /ajax/deletelink/{pk}/ | Yes | Called from the settings page to delete a link without leaving the page. |
| /ajax/likeactivity/{pk}/ | Yes | Called from the activities to like an activity without leaving the page. |
| /ajax/follow/{username}/ | Yes | Called from the profiles to follow a user without leaving the page. |
| /ajax/changelanguage/ | Yes | Triggered from the dropdown to change the language available on all pages. |
| /ajax/moderatereport/{report}/{action}/ | Yes | In staff page to manage reports, allows staff to moderate multiple reports in a row without leaving the page. |
| /ajax/reportwhatwillbedeleted/{report}/ | Yes | A popup shown when a staff member tries to delete a reported item to warn them of all the other items that will be cascadely deleted. |
| /ajax/successedit/ | Yes | A simple page to use on successful edit when ajax is disabled for an item view. |

- Full details of the configuration of each page in: `magi/default_settings.py`
- Full details of the implementation of each page in `magi/views.py`

## Default collections

| Name | Class | Model | Details |
|------|-------|-------|---------|
| user | UserCollection | User | <ul><li>Reportable.</li><li>ItemView corresponds to the profile.</li><li>AddView is disabled (use signup page instead).</li><li>EditView is staff only, users may edit their profiles using the settings page.</li><li>ListView is enabled but likely to be used mostly when showing followers/following or likes for an activity, in an ajax popup.  |
| activity | ActivityCollection | Activity | <ul><li>Activities posted by the community, with likes and comments.</li><li>Has an empty shortcut that corresponds to the homepage, allowing the homepage to be the list of activities.</li><li> Reportable.</li></ul> |
| account | AccountCollection | `ACCOUNT_MODEL` in settings | <ul><li>Also called "leaderboard", corresponds to the list of accounts.</li><li>That's the page users see to discover other users. It links to the profiles.</li><li>ItemView is enabled but is very likely to be used only in reports view.</li><li>Reportable.</li></ul> |
| notification | NotificationCollection | Notification | <ul><li>Only ListView is enabled.</li><li>Available as a small popup from the nav bar or as a separate page.</li><li>Notifications are generated automatically when something happens that might interest the user.</li></ul> |
| report | ReportCollection | Report | <ul><li>Uses collection types, with types corresponding to reportable collections.</li><li>People who report can see/edit their own reports, but only staff can list all the reports and take actions.</ul> |

- Default collections are in `magi/magicollections.py`

### Collections disabled by default

| Name | Class | Model | Details |
|------|-------|-------|---------|
| donate | DonateCollection | DonationMonth | Page with a link to allow user to donate money to support the development and maintenance of the website. Pages to add / edit months allow staff members to keep track of the budget and show a % of funds + all the donators for that month. |
| badge | BadgeCollection | Badge | Badges can be used to show recognition when a member of the community does something. It's mostly used for donators, but can also be used as prizes when participating in a contest or for annual community rewards. |

These 2 collections allow [the author of MagiCircles](http://db0.company) to monetize the platforms, pay for the server and pay for the development time needed to make these websites available.

For this reason, it is not allowed to enable these 2 collections if you are using MagiCircles yourself (outside of Circles). Only [the author of MagiCircles](http://db0.company) is allowed to monetize websites that use MagiCircles, except when given explicit authorization. [[Join Circles]].

# ℹ︎ See also: [[Enable and disable existing collections and pages]]

# → Next: [[Website settings]]