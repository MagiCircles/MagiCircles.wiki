*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Transform images before saving them]]*

It's recommended to add the choices in your field and let django validators and your database engine do the work for you.

If for some reason you can't or don't want to enforce it at the model level, you can enforce the choices at the form level (when using MagiForm):

```python
class Idol(MagiModel):
    LANGUAGE_SOFT_CHOICES = (
        ('en', _('English')),
        ('es', _('Spanish')),
    )
    i_language = models.CharField(max_length=10)
```

# → Next: [[Use an internal cache for foreign keys in models]]