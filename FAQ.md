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

## Common bugs in setup

**Everything inside my Vagrant cannot use the internet.**

To make sure this is the issue, try typing `ping google.com` in the Vagrant VM. 
If that fails, check this post:
https://serverfault.com/questions/453185/vagrant-virtualbox-dns-10-0-2-3-not-working

**I need to use the settings in secrets.py**

Get BlackBox set up with this link: https://github.com/StackExchange/blackbox#blackbox.
You should run `blackbox_edit_start secrets.py.pgp` to decrypt it to secrets.py. Now your
code can access the variables inside. If you edit this file, make sure to encrypt it again
and push your changes as secrets.py.pgp. Note that this file is ignored by git,
so you shouldn't be able push it in cleartext. Don't.