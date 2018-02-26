*↑ Parent: [[Collections]]*

*← Previous: [[MagiCollection]]*

To customize the form that will be used when adding and editing an item, you can create your own form class in `forms.py`. Your class must inherit from `MagiForm`.

If you don't provide a custom form class, `AutoForm` will be used, which will automatically detect which fields to display, which widget should be used for each and whether or not it's required.

```python
from django import forms
from magi.forms import AutoForm

class EventForm(AutoForm):
    start_date = forms.DateField(label=_('Beginning'))
    end_date = forms.DateField(label=_('End'))

    class Meta:
        model = models.Event
        fields = '__all__'
        optional_fields = ('end_date',)
        save_owner_on_creation = True
```

MagiForm's behavior is similar to [Django forms](https://docs.djangoproject.com/en/1.7/topics/forms/), while `AutoForm` will try to detect automatically what should be the fields in the form.

![](http://i.imgur.com/CjYBkCO.png)

If you want to add some extra logic at the initialization of the form, you can override `__init__`:

```python
class CardForm(AutoForm):
    def __init__(self, *args, **kwargs):
        super(CardForm, self).__init__(*args, **kwargs)
        self.fields['skill_details'].label = _('Skill details')

    ...
```

If you want to add some extra logic before saving the item in the dabatase, you can override `save`:

```python
class CardForm(AutoForm):
    def save(self, commit=False):
	instance = super(CardForm, self).save(commit=False)
    instance.score = instance.score / 100
    if commit:
            instance.save()
	return instance

    ...
```

If you want to do something depending on a specific field that changed, you can save the previous value in `__init__` and add your logic in `save`. This can be useful to update cached foreign keys.

```python
class CardForm(AutoForm):
    def __init__(self, *args, **kwargs):
        super(CardForm, self).__init__(*args, **kwargs)
        self.previous_member_id = None if self.is_creating else self.instance.member_id

    def save(self, commit=False):
        instance = super(CardForm, self).save(commit=False)
        if self.previous_member_id != instance.member_id:
            instance.update_cache_member()
        if commit:
            instance.save()
        return instance

    ...
```

# ℹ︎ See also: [[MagiForm settings]]
# → Next: [[MagiFiltersForm]]