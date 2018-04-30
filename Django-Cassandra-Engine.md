This documents how to use Cassandra as backend database in Django.

[Django Cassandra Engine](https://r4fek.github.io/django-cassandra-engine/) is and open-source which integrates [cqlengine](http://cqlengine.readthedocs.io/en/latest/topics/models.html) and [Python Cassandra Driver](https://datastax.github.io/python-driver/index.html) to better work with Django framework.

Find source code [here](https://github.com/r4fek/django-cassandra-engine)

### Installation

`$ pip install django-cassandra-engine`

### Connect to Cassandra

- Add django-cassandra-engine to `INSTALLED_APPS` in settings.py file:

```python
    INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'ezcook17',
    'django_cassandra_engine',
]
```

- Change `DATABASES` setting:

```python
DATABASES = {
        'default': {
            'ENGINE': 'django_cassandra_engine',
            'NAME': 'db',  # your database name
            'TEST_NAME': 'test_db',
            'HOST': 'db1.example.com,db2.example.com', # your database ip. eg.'127.0.0.1'
            'OPTIONS': {
                'replication': {
                    'strategy_class': 'SimpleStrategy',
                    'replication_factor': 1
                }
            }
        }
    }
```

- Define some model(s) in `models.py`:

```python
class RecipeModel(DjangoCassandraModel):
    class Meta:
        get_pk_field='id'
    id = columns.UUID(primary_key=True, default=uuid.uuid1())
    title = columns.Text()
    content = columns.Text(max_length=100)
    owner = columns.Text()
    ingredients = columns.Map(columns.Text(), columns.Float(), required=False)
    post_time = columns.DateTime()
```

Django Cassandra Engine will create keyspace and tables for you and map the model to database. For more detail about Database type click [here](http://cqlengine.readthedocs.io/en/latest/topics/models.html#column-types)

- Run `./manage.py sync_cassandra` to sync your models with Cassandra. 

You'll see:
```
Creating keyspace db..
Syncing ezcook17.models.UserModel
```

---

How we use it in Ezcook17:

By integrating this library, we are likely able to use Django in the same way as we use django's db lib. Django Cassandra Engine provides helpful API to interact with cassandra and then create objects for us. We don't need to create cql by ourself to access the db. 

Example: More model method click [here](http://cqlengine.readthedocs.io/en/latest/topics/models.html#model-methods)

```python
# get user object by selecting username
user = UserModel.objects.filter(username=str(request.user)).get() 

# create model and insert data into database 
post_model = RecipeModel.objects.create(id = uuid.uuid1(), title=post.title, content=post.content, owner=str(request.user), post_time=datetime.now())

# get all data from the table
posts = RecipeModel.objects.all()
```

Django supports multiple Database. For our project, we use Cassandra as secondary Database because Django Cassandra Engine hasn't yet support authenticate user. We still need to store the user in some relation db to work with Django's authentication system.
