Error codes are hard-coded into the code because I am good coder.

|Errno|Description|End user fix|Developer fix|
|---|---|---|---|
|<h2>1</h2>|No post(s) in post_list available.|The server couldn't load the requested post information. Check your internet connection and try again.|Ensure your web server is running properly and that you have content in your model database schema. Ensure that you have referred to your models correctly and try using the Django admin interface to diagnose the issue. And make sure you actually have content in the SQLite db lol.
|<h2>2</h2>|No information found in class Information(models.Model) for infotext = models.CharField.|The server couldn't load the requested post information. Check your internet connection and try again.|Please fill something in Django Admin! If already filled, ensure your web server is running properly and that you have content in your model database schema. Ensure that you have referred to your models correctly and try using the Django admin interface to diagnose the issue.
|<h2>3</h2>|404 Error for Post object.|The post you tried to look for doesn't exist. Check if there is a typo in the web address.|This is usually intended behaviour - when a user stumbles upon a deleted/non-existent post they should be served this error. However, if it is not, that means Post object was unable to be located, ensure that your views are correctly connected to your models, and that your templates are using the context provided by views. Also do note that you can customise this error message in .env since it is intended end-user facing behaviour.
|<h2>4</h2>|local_settings.py was not defined||Check settings.py to see if you can access local_settings.py. Both should be in the same `potato` directory. If left unfixed, OAuth2 will fail and in most cases the server will result in a fatal exception. Otherwise, all settings will run on the default as defined in settings.py.
|<h2>5</h2>|Undefined user.|Check that you're logged into PotatoBoard.|Check SQLite database migrations and models - should be a ForeignKey referencing settings.AUTH_USER_MODEL. Ensure integrity of db.


Still experiencing problems?
- Email tysk@adrian.id.au if you're using TYSK PotatoBoard
- For all other PotatoBoard instances, check with your admin
- Open an issue on [GitHub](https://github.com/aidswidjaja/issues)