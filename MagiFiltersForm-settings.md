*↑ Parent: [[References]]*

*← Previous: [[MagiForm settings]]*

In your `MagiFiltersForm`, you may configure your fields using `MagiFilter` objects, which take the following named parameters:

| Name | Description | Default | Example |
|------|-------------|---------|---------|
| allow_csv | When `multiple` is unabled or the field is a MultipleChoiceField, is it allowed to provide values as comma separated? Example: `?rarity=SR,UR`. When csv is not allowed, values must be provided as a list like so: `?rarity=SR&rarity=UR` | True | |
| multiple | allow multiple values separated by commas. Set to `False` if your value may contain commas. | True | |
| noop | Will not affect the queryset. Useful when you need a GET parameter that does something else than filtering, such as changing the way items are displayed. | False | |
| operator_for_multiple | When multiple is enabled, what should be the operation? Choices are: `OrContains`, `OrExact` or `And`. | Depends on field type. | MagiFilterOperator.OrExact |
| selector | will be the name of the field by default | None (will use the name of the filter field) | 'owner__username' |
| selectors | same as selector but works with multiple values. | None (will use selector) | ['card__name', 'card__japanese_name'] |
| to_queryset | function that takes form, queryset, request, value and returns a queryset. Optional, will filter automatically. `selector`, `selectors` and `multiple` are ignored when specified. | None (default behavior) | lambda form, queryset, request, value: queryset.filter(name__in=['a', 'b'] if value == 'a_or_b' else queryset) |
| to_value | function that takes the value and transforms the value if needed. May receive a string or a list. | None (will not transform the value) | lambda value: value + 1 |

# ℹ︎ See also: [[MagiFiltersForm]]
# → Next: [[Single pages settings]]