*↑ Parent: [[MagiCollection]]*

*← Previous: [[Item types]]*

![](http://i.imgur.com/3ZIP11o.png)

:warning: This is a work in progress. The following guide doesn't work yet. Currently, API endpoints have to be done manually.

API endpoints are based on Django-Rest-Framework. Refer to [the documentation](http://www.django-rest-framework.org/) to learn more.

MagiCircles provides the following:
- [MagiSerializer](#magiserializer)

## MagiSerializer

Make your serializers inherit from `MagiSerializer` instead of the regular `ModelSerializer`.

It will:
- Save the owner when you create the object if `save_owner_on_creation` is set to `True` in Meta
- Compress the images with TinyPNG before saving them

You may override `post_save` and `pre_save` (and call the super for each) in your serializer to add extra logic.

- `pre_save` takes validated_data
- `post_save` takes validated_data and the instance created/edited

## ImageField

Use `ImageField` to return the full URLs of the images in your API endpoints:

```python
from api.serializers import MagiSerializer, ImageField

class CardSerializer(MagiSerializer):
    image = ImageField(required=True)

    class Meta:
        models = models.Card
        fields = ('id', 'name', 'image')
```

Your endpoint will return:

```json
{
   id: 501,
   name: "Go Ahead!",
   image: "http://i.bandori.party/u/c/501Kasumi-Toyama-Pure-LYS54o.png",
}
```

## IField

If you followed the recommended way to store choices using integers, you might want to return the human readable values in your endpoints. `IField` can help with that.

```python
from api.serializers import MagiSerializer, IField

class CardSerializer(MagiSerializer):
    i_attribute = IField(models.ENGLISH_ATTRIBUTE_DICT)

    ...
```

With this, for example, even though the value saved in the database is `1`, the value returned in the json object will be "Smile". Similarly, the value expected when creating/updating will be "Smile" and not `1`.

## Full Example

```python
from rest_framework import viewsets
from api import permissions
from api.serializers import MagiSerializer

class CardSerializer(MagiSerializer):
    class Meta:
        model = models.Card
        save_owner_on_creation = True
        fields = ('id', 'name', 'japanese_name')

class CardViewSet(viewsets.ModelViewSet):
    queryset = models.Card.objects.all()
    serializer_class = CardSerializer
    permission_classes = (api_permissions.IsStaffOrReadOnly, )
```

# → Next: [[MagiForm]]