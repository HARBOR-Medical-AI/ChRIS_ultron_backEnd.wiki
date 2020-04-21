## Abstract

This page describes the configuration files required by the single-machine production deployment of the ChRIS backend services. Those files can contain secret variables such as API keys and authentication passwords as well as other configuration variables.

## Currently required files
* ``.chris.env``
* ``.chris_db.env``
* ``.chris_store.env``
* ``.chris_store_db.env``
* ``.pfcon_service.env``
* ``.swift_service.env``

Those files should be copied within a ``secrets`` folder created inside the source of the repo, like:

```bash
git clone https://github.com/FNNDSC/ChRIS_ultron_backend
cd ChRIS_ultron_backend
mkdir secrets
```


## Secret configuration file options

### ``.chris.env`` 

```bash
DJANGO_SETTINGS_MODULE=config.settings.production
DJANGO_ALLOWED_HOSTS=*  
DJANGO_SECRET_KEY="key1"
DJANGO_CORS_ORIGIN_ALLOW_ALL=true
DJANGO_CORS_ORIGIN_WHITELIST=babymri.org
STATIC_ROOT=/home/localuser/mod_wsgi-0.0.0.0:8000/htdocs/static/
DATABASE_HOST=chris_db
DATABASE_PORT=3306
CHRIS_STORE_URL=http://chrisstore:8010/api/v1/
SWIFT_CONTAINER_NAME=users
SWIFT_AUTH_URL=http://swift_service:8080/auth/v1.0
CELERY_BROKER_URL=pyamqp://queue:5672
PFCON_HOST=pfcon_service
PFCON_PORT=5005
CHRIS_DEBUG_QUIET=true
```

### ``.chris_db.env``

```bash
MYSQL_ROOT_PASSWORD=password1
MYSQL_DATABASE=chris
MYSQL_USER=chris
MYSQL_PASSWORD=password2
```

### ``.chris_store.env``

```bash
DJANGO_SETTINGS_MODULE=config.settings.production
DJANGO_ALLOWED_HOSTS=*
DJANGO_SECRET_KEY="key2"
DJANGO_CORS_ORIGIN_ALLOW_ALL=true
DJANGO_CORS_ORIGIN_WHITELIST=babymri.org
DATABASE_HOST=chris_store_db
DATABASE_PORT=3306
SWIFT_AUTH_URL=http://swift_service:8080/auth/v1.0
SWIFT_CONTAINER_NAME=store_users
```

### ``.chris_store_db.env``

```bash
MYSQL_ROOT_PASSWORD=password3
MYSQL_DATABASE=chris_store
MYSQL_USER=chris
MYSQL_PASSWORD=password4
```

### ``.pfcon_service.env``

```bash
PFCON_USER=
PFCON_PASSWORD=
```

### ``.swift_service.env``

```bash
SWIFT_USERNAME=chris:password5
SWIFT_KEY=key3
```