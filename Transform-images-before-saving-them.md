*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Store JSON]]*

It's generally recommended to compress/resize images asynchronously and by keeping the original image.

# ℹ︎ See: [[MagiModel images]]

If for some reason, you would like to save the images directly compressed and resized when the form is being submitted, and not keep the original, you can do it like so:

1. Provide a `tinypng_settings` dictionary in your MagiModel to let your future MagiForm know how to transform your images before saving them. For the full details of the dictionary, see ⎡[[Optimize images with TinyPNG]]⎦.

1. In the `Meta` of your [[MagiForm]], add the image field name to `tinypng_on_save`:

`${PROJECT}/forms.py`:
```python
class CardForm(AutoForm):
    class Meta(AutoForm.Meta):
        ...
        tinypng_on_save = ['image']
```

# → Next: [[Check choices at form level instead of model level]]