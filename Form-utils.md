*↑ Parent: [[Utils]]*

*← Previous: [[MagiModel utils]]*

```python
from magi.utils import changeFormField
```

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| changeFormField | Change the type of a form field. Ex: from a forms.CharField to a forms.IntegerField | form, field_name, to_new_field, new_parameters={} | None |
| formFieldFromOtherField | Same as `changeFormField` but returns the field instead of changing the field within the form. | field, to_new_field, new_parameters={} | The new field |
| newOrder | See [[Python utils]] | | |
| markdownHelpText | Returns a help text you can use to link to the documentation for Markdown. Will be automatically called if you use a `m_` field. | request=None | marked safe formatted string |
| flaticonHelpText | Returns a help text you can use to link to the options available for flaticons.<pre>def __init__(self, *args, **kwargs):<br>    super(TheForm, self).__init__(*args, **kwargs)<br>    if 'flaticon' in self.fields:<br>    self.fields['flaticon'].help_text = flaticonHelpText(self.fields['flaticon'].help_text)</pre> | help_text=None | marked safe formatted string |

## ManyToManyCSVField

todo

## ColorFormField

To use with `ColorField`, see [[More model field types]].

# → Next: [[Python utils]]