*↑ Parent: [[Utils]]*

*← Previous: [[Templates utils]]*

All the following functions are available in all pages. You can call them from any javascript file, as long as it's included after the inclusion of all the main Javascript files.

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| disableButton | Make any button not clickable. Can be useful to avoid allowing someone to click a button again after it's been clicked. See also ⎡[Make a form only submittable once](https://github.com/MagiCircles/MagiCircles/wiki/HTML-elements-with-automatic-Javascript-behavior#make-a-form-only-submittable-once)⎦. | button | None |
| gettext | Get the translation of a term. In python, you need to provide this translation in `JAVASCRIPT_TRANSLATED_TERMS` MagiCircles settings. | term | translated string |
| freeModal | Show a bootstrap modal. <ul><li>Use true for modal_size to not change the size</li><li>Use 0 for buttons to remove all buttons</li><li>modal_size can be `md`, `lg` or `sm`</li></ul> | title, body, buttons=(Go button that closes the modal), modal_size='lg' | None |
| confirmModal | Show a modal to confirm a critical action. It takes a callback that you can use to perform the action. | onConfirmed, onCanceled=undefined, title=gettext('Confirm'), body=gettext('You can\'t cancel this action afterwards.') | None |
| genericAjaxError | You may use this function to handle errors in your ajax calls. It will simply display the error in an alert | xhr, ajaxOptions, thrownError | None |
| directAddCollectible | To be used with buttons to add an item to your collection. Instead of loading the form to add in a modal, will attempt to load it in the background and submit it, then update the counter of total collected items. uniquePerOwner can also be set in data-unique-per-owner. | buttons, uniquePerOwner (optional, default=False) | None |

# ↓ Children

- [[HTML elements with automatic Javascript behavior]]

# → Next: [[More]]