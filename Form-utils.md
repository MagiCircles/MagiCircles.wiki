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


# → Next: [[Python utils]]