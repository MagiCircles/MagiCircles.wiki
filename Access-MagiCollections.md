*← Previous: [[Python utils]]*

- From anywhere:
  ```python
  from magi.utils import getMagiCollections, getMagiCollection

  print len(getMagiCollections())
  print getMagiCollection('idol').name
  ```
- From an instance of a model (`MagiModel`):
  ```python
  from magi import models

  user = models.User.objects.get(id=1)
  print user.collection.name
  ```
  (will call `getMagiCollection` using `user.collection_name`)

Both are not recommended, and you'll usually find other ways to get the information you need than by accessing the collection object.

# → Next: [[Optimize images with TinyPNG]]