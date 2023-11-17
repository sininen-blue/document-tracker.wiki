### admin html files location
https://github.com/sininen-blue/document-tracker/tree/main/django_main/templates/admin

``django_main/templates/admin/``

### admin css files location
https://github.com/sininen-blue/document-tracker/tree/main/django_main/document_tracker/static/admin/css

``django_main/document_tracker/static/admin/css/``

### django admin customization tutorial (this kind of sucks)
https://docs.djangoproject.com/en/4.2/intro/tutorial07/#customize-the-admin-look-and-feel

# Process

basically what you do is you get a file from here (you can find this link in the tutorial)

These files are the ones that are used by django, and to edit them we need to override them in our project

``https://github.com/django/django/tree/main/django/contrib/admin/templates/admin``

like ``login.html``, or something else and you copy that file into the html file location for our project (``django_main/templates/admin/``)

Then you can edit it

If you want to edit css files, you can find them here ``https://github.com/django/django/tree/main/django/contrib/admin/static/admin/css``.

Again, same thing, just copy a file you want to change and put it into where we keep the admin css files in our project
