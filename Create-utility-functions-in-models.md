*↑ Parent: [[Models recommendations]]*

*← Previous: [[Use an internal cache for foreign keys in models]]*

It's very likely that you'll need to do something to the fields of your models, and you won't be using most of them as they are stored in the database. In that case, it's recommended to add properties to your model classes.

Example:
- Instead of:
  ```python
  today = datetime.date.today()
  idols = models.Idol.objects.all()
  for idol in idols:
      idol.age = today.year - idol.birthdate.year - ((today.month, today.day) < (idol.birthdate.month, idol.birthdate.day))
  ```
- Do:
  ```python
  class Idol(MagiModel):
      ...
      birthdate = models.DateField(_('Birthdate'))

      @property
      def age(self):
          return today.year - self.birthdate.year - ((today.month, today.day) < (self.birthdate.month, self.birthdate.day))
  ```
  ```html
  {% for idol in idols %}
  <div>{{ idol.age }}</div>
  {% endfor %}
  ```

# → Next: [[Save choices values as integer rather than strings]]