*↑ Parent: [[Python utils]]*

*← Previous: [[Optimize images with TinyPNG]]*

Validators may be used on forms and models.

#### FutureOnlyValidator and PastOnlyValidator

```python
from magi.utils import PastOnlyValidator

class Account(MagiModel):
    ...
    start_date = models.DateField(validators=[PastOnlyValidator])
```

In this example, if you try to set the start_date to some time in the future, it will raise an error.

# → Next: [[Avoid generating translation terms for terms already available in Django framework]]