# How to set up the django environment 
First, you need to install python3 in your device. After that, you can just type in `pip install Django` to install Django. Or you can also use anaconda to install this. Like typing `conda install django`.

To start a project, you can type the below command line:
```
django-admin.py startproject myProject
cd myProject
python manage.py migrate
```
And you should see something like this.
```
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying sessions.0001_initial... OK
```
After this, your project is mostly settle down already. The project's root will be like the below.
```
myProject/
├── manage.py
└── mysite
    ├── __init__.py
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```
In the end, you can run the server by typing `python manage.py runserver` and then go to http://127.0.0.1:8000/ to take a look, if you see the page like below, that means you are all set!

![Figure 2](https://github.com/Azurisky/Foundation-of-software-engineering/blob/master/Django/2.png)