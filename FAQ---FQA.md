## Django

**Should I name my model singular or plural?**

**Singular**. Django will automatically [add an 's'][django-plural] to the class name when printing a plural name,
like in the Admin page.

If your model has a non-'s' plural (English 'story' / 'stories', Latin 'alumnus' / 'alumni', Greek 'amoeba' / 'amoebae', etc.), you may set the plural manually:

```py
class Story(models.Model):
    class Meta:
        verbose_name_plural = "stories"
```

[django-plural]: https://docs.djangoproject.com/en/2.2/ref/models/options/#verbose-name-plural