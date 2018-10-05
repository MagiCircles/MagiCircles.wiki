*↑ Parent: [[References]]*

*← Previous: [[Files tree]]*

Some collections are enabled by default.

| About | Details |
|-------|---------|
| <ul><li>**Class**: UserCollection</li><li>**Model**: User</li></ul> | <ul><li>ItemView corresponds to the profile.</li><li>AddView is disabled (use signup page instead).</li><li>EditView is staff only, users may edit their profiles using the settings page.</li><li>ListView is enabled but likely to be used mostly when showing followers/following, likes for an activity and who you can send private messages to, in an ajax popup.</li><li>[User documentation](https://github.com/MagiCircles/Circles/wiki/Report)</li><li>Reportable.</li></ul>  |
| <ul><li>**Class**: AccountCollection</li><li>**Model**: `ACCOUNT_MODEL` in settings</li></ul> | <ul><li>Also called "leaderboard", corresponds to the list of accounts.</li><li>That's the page users see to discover other users. It links to the profiles.</li><li>ItemView is enabled but is very likely to be used only in reports view.</li><li>Reportable.</li></ul> |
| <ul><li>**Class**: ActivityCollection</li><li>**Model**: Activity</li></ul> | <ul><li>Activities posted by the community, with likes and comments.</li><li>Has an empty shortcut that corresponds to the homepage, allowing the homepage to be the list of activities.</li><li> Reportable.</li><li>[User documentation](https://github.com/MagiCircles/Circles/wiki/Create-an-Activity)</li></ul> |
| <ul><li>**Class**: NotificationCollection</li><li>**Model**: Notification</li></ul> | <ul><li>Only ListView is enabled.</li><li>Available as a small popup from the nav bar or as a separate page.</li><li>Notifications are generated automatically when something happens that might interest the user.</li><li>Users can configure notifications they receive by email via the settings page.</li></ul> |
| <ul><li>**Class**: ReportCollection</li><li>**Model**: Report</li></ul> | <ul><li>Allows users and active moderators to report inappropriate or incorrect content.</li><li>Uses [[Item Types]], with types corresponding to reportable collections.</li><li>People who report can see/edit their own reports, but only staff can list all the reports and take actions.</ul> |
| <ul><li>**Class**: StaffDetailsCollection</li><li>**Model**: StaffDetails</li></ul> | <ul><li>Available to staff members only, allowing them to personalize their section on the about page.</li></ul> |

- Default collections are in `magi/magicollections.py`

### Collections disabled by default

| About | Details |
|-------|---------|
| <ul><li>**Class**: DonateCollection</li><li>**Model**: DonationMonth</li></ul> | <ul><li>Page with a link to allow user to donate money to support the development and maintenance of the website.</li><li>Pages to add / edit months allow staff members to keep track of the budget and show a % of funds + all the donators for that month.</li><li>[User documentation](https://patreon.com/db0company)</li></ul> |
| <ul><li>**Class**: BadgeCollection</li><li>**Model**: Badge</li></ul> | <ul><li>Badges can be used to show recognition when a member of the community does something.</li><li>It's mostly used for donators, but can also be used as prizes when participating in a contest or for annual community rewards.</li><li></li></ul> |
| <ul><li>**Class**: StaffConfigurationCollection</li><li>**Model**: StaffConfiguration</li></ul> | <ul><li>[[Staff configurations]]</li><li>[User documentation]()</li></ul> |

DonateCollection and BadgeCollection allow [the author of MagiCircles](http://db0.company) to monetize the platforms, pay for the server and pay for the development time needed to make these websites available.

For this reason, it is not allowed to enable these 2 collections if you are using MagiCircles yourself (outside of Circles). Only [the author of MagiCircles](http://db0.company) is allowed to monetize websites that use MagiCircles, except when given explicit authorization. [[Join Circles]].

# ℹ︎ See also: [[Enable and disable existing collections and pages]]

# → Next: [[Website settings]]
