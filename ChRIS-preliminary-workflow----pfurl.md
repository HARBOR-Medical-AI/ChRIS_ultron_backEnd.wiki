# ChRIS preliminary workflow -- pfurl

## Abstract

This page describes preliminary interactions with the ChRIS Ultron Back End (CUBE) using ``pfurl``. It logs in, and queries for available plugins.

## Preconditions

### Backend user

At least one user with name/password combination as

* ``chris``/``chris1234``

### Containerized data/processing services:

* ``pfcon``
* ``pfioh``
* ``pman``

as started by the ``docker-make-chris_dev.sh`` shell script in the source repository checkout.

## GET homepage

### Call

```bash
pfurl --auth chris:chris1234 --verb GET --raw --http 10.17.24.163:8000/api/v1/ \
    --quiet | underscore print --color
```
### Receive

```javascript
{
  "collection": {
    "items": [ ],
    "links": [
      { "href": "http://10.17.24.163:8000/api/v1/tags/", "rel": "tags" },
      { "href": "http://10.17.24.163:8000/api/v1/plugins/", "rel": "plugins" }
    ],
    "queries": [
      {
        "data": [
          { "name": "name", "value": "" },
          { "name": "min_id", "value": "" },
          { "name": "max_id", "value": "" },
          { "name": "min_creation_date", "value": "" },
          { "name": "max_creation_date", "value": "" }
        ],
        "href": "http://10.17.24.163:8000/api/v1/search/",
        "rel": "search"
      }
    ],
    "version": "1.0",
    "href": "http://10.17.24.163:8000/api/v1/"
  }
}
```

## GET list of plugins

### Call
```bash
pfurl --auth chris:chris1234 --http 10.17.24.163:8000/api/v1/plugins/ \
    --quiet | underscore print --color
```

### Receive

```javascript
{
  "collection": {
    "items": [
      {
        "links": [
          {
            "href": "http://10.17.24.163:8000/api/v1/plugins/2/parameters/",
            "rel": "parameters"
          },
          {
            "href": "http://10.17.24.163:8000/api/v1/plugins/2/instances/",
            "rel": "instances"
          }
        ],
        "data": [
          { "name": "name", "value": "simpledsapp" },
          { "name": "dock_image", "value": "fnndsc/pl-simpledsapp" },
          { "name": "type", "value": "ds" }
        ],
        "href": "http://10.17.24.163:8000/api/v1/plugins/2/"
      },
      {
        "links": [
          {
            "href": "http://10.17.24.163:8000/api/v1/plugins/4/parameters/",
            "rel": "parameters"
          },
          {
            "href": "http://10.17.24.163:8000/api/v1/plugins/4/instances/",
            "rel": "instances"
          }
        ],
        "data": [
          { "name": "name", "value": "pacsretrieve" },
          { "name": "dock_image", "value": "fnndsc/pl-pacsretrieve" },
          { "name": "type", "value": "ds" }
        ],
        "href": "http://10.17.24.163:8000/api/v1/plugins/4/"
      },
      {
        "links": [
          {
            "href": "http://10.17.24.163:8000/api/v1/plugins/1/parameters/",
            "rel": "parameters"
          },
          {
            "href": "http://10.17.24.163:8000/api/v1/plugins/1/instances/",
            "rel": "instances"
          }
        ],
        "data": [
          { "name": "name", "value": "simplefsapp" },
          { "name": "dock_image", "value": "fnndsc/pl-simplefsapp" },
          { "name": "type", "value": "fs" }
        ],
        "href": "http://10.17.24.163:8000/api/v1/plugins/1/"
      },
      {
        "links": [
          {
            "href": "http://10.17.24.163:8000/api/v1/plugins/3/parameters/",
            "rel": "parameters"
          },
          {
            "href": "http://10.17.24.163:8000/api/v1/plugins/3/instances/",
            "rel": "instances"
          }
        ],
        "data": [
          { "name": "name", "value": "pacsquery" },
          { "name": "dock_image", "value": "fnndsc/pl-pacsquery" },
          { "name": "type", "value": "fs" }
        ],
        "href": "http://10.17.24.163:8000/api/v1/plugins/3/"
      }
    ],
    "links": [{ "href": "http://10.17.24.163:8000/api/v1/", "rel": "feeds" }],
    "queries": [
      {
        "data": [
          { "name": "name", "value": "" },
          { "name": "dock_image", "value": "" },
          { "name": "type", "value": "" },
          { "name": "min_creation_date", "value": "" },
          { "name": "max_creation_date", "value": "" }
        ],
        "href": "http://10.17.24.163:8000/api/v1/plugins/search/",
        "rel": "search"
      }
    ],
    "version": "1.0",
    "href": "http://10.17.24.163:8000/api/v1/plugins/"
  }
}
````

In the above, the ``pl-simplefsapp`` plugin container is plugin instance ``1``.

## Run the ``pl-simplefsapp`` container

### Call

#### Using httpie
```bash
http -a chris:chris1234 POST http://10.17.24.163:8000/api/v1/plugins/1/instances/ \
Content-Type:application/vnd.collection+json \
Accept:application/vnd.collection+json \
template:='{"data":[{"name":"dir","value":"./"}, {"name":"previous","value":""}]}'
```

### Using pfurl
```bash
pfurl --auth chris:chris1234 --verb POST --http 10.17.24.163:8000/api/v1/plugins/1/instances/ \
--content-type application/vnd.collection+json \
--jsonwrapper 'template' --msg '
{"data":
    [{"name":"dir",
      "value":"./"}, 
     {"name":"previous",
      "value":""}]
}' \
--quiet | underscore print --color
```