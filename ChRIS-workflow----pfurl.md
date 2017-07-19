# ChRIS workflow -- pfurl

## Abstract

This page describes interacting with the ChRIS Ultron Back End (CUBE) using ``pfurl``.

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