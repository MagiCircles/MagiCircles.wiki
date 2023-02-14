*↑ Parent: [[Javascript utils]]*

### HTML elements with automatic Javascript behavior

There are some classes you can add to your HTML elements that will automatically make them do something for you. It allows you to avoid loading a Javascript file just to run something simple and common.

#### Load an Ajax page in a modal

- Add an attribute `data-ajax-url` to any button or link.

```html
<a href="/something/" data-ajax-url="/ajax/something/"></a>
```

It will open the ajax version of the page in a bootstrap modal instead of opening a new page. Users may right click on the link to open the original link in a new tab if they want. It will also open the page if they disable Javascript.

While the ajax page is loading, the button or link clicked transforms into a loader.

In case of an error, the default function `genericAjaxError` will be called.

When the page is loaded within the modal, the browser URL changes without reloading the page. This allows users to easily bookmark or share a specific page.

If the user uses the back button of their browser, the modal will be closed, behaving like it was loaded as a new page, which is the behavior users expect.

You may configure this further using the following attributes:
- `data-ajax-show-button`: If set to `true`, will show the default ajax button "Go" which simply closes the modal on click. Otherwise, no button will be visible and the user may close the modal using the top right cross, by clicking outside of the modal or by using the back button in browser
- `data-ajax-title`: By default, the title of the modal will be the inner HTML of the clicked button or link. You may specify a different title here.
- `data-modal-size`: Specify the size of the modal. Choices are `md`, `lg` and `sm`. Default size is `lg`.
- `data-ajax-handle-form`: If your loaded ajax page contains forms, you may set this to `true` to make the form response appear in this modal as well. Make sure the page loaded in response to this form is also in ajax (doesn't contain the page's boilerplate).
    -  If you need the form response to be displayed in a modal of a different size, you may provide `data-ajax-modal-after-form-size`
    -  It will understand that you got an error if your return form response contains a `form` with `.error-list`, and handle the form within the modal again (without changing the size)

#### Load an Ajax page in a popover

- Add attributes `data-ajax-popover` and `title` to any button or link:

```html
<a href="/something/" data-ajax-popover="/ajax/something/" title="something"></a>
```

It will open the ajax version of the page in a bootstrap modal instead of opening a new page. Users may right click on the link to open the original link in a new tab if they want. It will also open the page if they disable Javascript.

While the ajax page is loading, the popover will open and display a loader.

In case of an error, the default function `genericAjaxError` will be called.

Unline modal loading, the URL doesn't change.

#### Smooth scroll to an anchor

- Add a class `.page-scroll` to any link to an anchor within the same page

![](http://i.imgur.com/jKxMLrX.gif)

#### Make a form only submittable once

- Add a class `.form-loader` to any button

It will show a loader inside the button when you click it, and make it invalid.
It should only be used for forms handled server side that expect a page reload (ie will not work if you use Ajax to submit the form)

#### Hide staff-only buttons

- Add a class `.staff-only` to any HTML element

It's important to hide staff only buttons by default, allowing staff members to easily take screenshots of our website similar to what everybody else can see, and share them.

A button in the bottom left corner of the website allows staff members to show all the staff only buttons.

#### Countdowns

- Add a class `.countdown` and an attribute `data-date` to any HTML element

The inner HTML will transform into a countdown before the date specified in `data-date`. The date must be specified in RFC2822 format. You may use the utility function `torfc2822` in python. See ⎡[[Python utils]]⎦.

It requires the [countdown javascript library](http://rendro.github.io/countdown/), which will be loaded asynchronosly only if at least one `.countdown` element is present in the page.

You may provide `data-format` to specify a sentence. For example: `data="Only {time} left! Play now!"` will display `Only 1 day 2 hours 5 minutes 36 seconds left! Play now!`. The `{time}` sentence will be translated, so it's recommended to make sure the sentence you provide is also translated.

#### Timezones

- Add a class `.timezone` to an HTMl element, with an inner element with a class `.datetime`

The date in the `.datetime` element must be specified in RFC2822 format. You may use the utility function `torfc2822` in python. See ⎡[[Python utils]]⎦.

It will display the date in a human readable, translated format in the timezone of the current user.

You may specify a different timezone using `data-to-timezone`. Example: `Asia/Tokyo`

You may also display how long ago that date was or is going to be in a human readable format by setting `data-timeago` to `true`. Example: `less than a minute ago`, `9 months ago`, ...

In that case, the user may put their mouse over this element to see the date in their local timezone in a booltstrap tooltip.

You can customize how the date gets displayed using `data-year`, `data-month`, `data-day`, `data-hour` and `data-minute`. They all default to `numeric` except month, which defaults to `long`.

| Data | Default | Options |
|------|---------|---------|
| `data-year-format` | `numeric` | `numeric` (e.g., 2012), `2-digit` (e.g., 12) |
| `data-month-format` | `long` | `numeric` (e.g., 3), `2-digit` (e.g., 03), `long` (e.g., March), `short` (e.g., Mar), `narrow` (e.g., M) ⚠️ Two months may have the same narrow style for some locales (e.g. May's narrow style is also M) |
| `data-day-format` | `numeric` | `numeric` (e.g., 1), `2-digit` (e.g., 01) |
| `data-hour-format` | `numeric` | `numeric` (e.g., 1), `2-digit` (e.g., 01) |
| `data-minute-format` | `numeric` | `numeric` (e.g., 1), `2-digit` (e.g., 01) |

ℹ️ It requires the [timeago javascript library](http://timeago.yarp.com/), which will be loaded asynchronosly only if at least one `.timezone` element with `data-timeago` set to `true` is present in the page.

```html
<span class="timezone" data-to-timezone="Asia/Tokyo" data-month-format="short">
  <span class="datetime">{{ some_date|torfc2822 }}</span>
  (<span class="current_timezone">UTC</span>)
</span>
```

#### Markdown

- Add a class `.to-markdown` to any HTML element

The content will be converted in HTML using the markdown format. It will also automatically transform links to become clickable. HTML is not considered part of the markdown format and will be escaped.

It requires the [marked javascript library](https://github.com/chjj/marked), which will be loaded asynchronosly only if at least one `.to-markdown` element is present in the page.

# → Next: [[More]]