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

- Run ./manage.py sync_cassandra to sync your models with Cassandra. 
The script will create the keyspace and tables for you

Django supports multiple Database. For our project, we use Cassandra as secondary Database.
