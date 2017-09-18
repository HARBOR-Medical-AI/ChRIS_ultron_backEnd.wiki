# ChRIS pl-dircopy workflow -- pfurl

## Abstract

This page describes interacting with the ChRIS Ultron Back End (CUBE) using ``pfurl`` and running a 'fs' type plugin called ``pl-dircopy``. Essentially, this copies data from a specified directory on the host filesystem into the ChRIS filesystem structure and creates a feed etc.

## Preconditions

### Backend user

At least one user with name/password combination as

* ``chris``/``chris1234``

### Containerized data/processing services:

* ``pfcon``
* ``pfioh``
* ``pman``

### Volume mapping

* Make sure that a volume mapping from the host to the ``chris_dev_backend`` and ``pfcon`` containers exists.
* Make sure that any directory directives that plugins must process are rooted in a volume mapping.

### Preliminary access

Follow the instructions here to effect preliminary interaction with CUBE.

## GET list of plugins and check for pl-dircopy plugin

### Call
```bash
pfurl --auth chris:chris1234 --http 10.17.24.163:8000/api/v1/plugins/ \
    --quiet | underscore print --color
```

Look through the list for ``pl-dircopy``. For example, let's say that this is located at

```javascript
http://10.17.24.163:8000/api/v1/plugins/8/
```
we can call

```bash
pfurl --auth chris:chris1234 --http 10.17.24.163:8000/api/v1/plugins/8/ \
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
            "rel": "parameters",
            "href": "http://10.17.24.163:8000/api/v1/plugins/8/parameters/"
          },
          {
            "rel": "instances",
            "href": "http://10.17.24.163:8000/api/v1/plugins/8/instances/"
          }
        ],
        "data": [
          { "value": "dircopy", "name": "name" },
          { "value": "fnndsc/pl-dircopy", "name": "dock_image" },
          { "value": "fs", "name": "type" }
        ],
        "href": "http://10.17.24.163:8000/api/v1/plugins/8/"
      }
    ],
    "links": [ ],
    "version": "1.0",
    "href": "http://10.17.24.163:8000/api/v1/plugins/8/"
  }
}
```
## GET parameter info for plugin

Follow the links provided to get information on the parameters for the plugin

### Call

```bash
pfurl --auth chris:chris1234 --http 10.17.24.163:8000/api/v1/plugins/8/parameters/ \
    --quiet | underscore print --color
```

### Receive

```javascript
{
  "collection": {
    "items": [
      {
        "links": [{ "rel": "plugin", "href": "http://10.17.24.163:8000/api/v1/plugins/8/" }],
        "data": [
          { "value": "dir", "name": "name" },
          { "value": "string", "name": "type" },
          { "value": true, "name": "optional" },
          { "value": "./", "name": "default" },
          { "value": "directory to be copied", "name": "help" }
        ],
        "href": "http://10.17.24.163:8000/api/v1/plugins/parameters/30/"
      }
    ],
    "links": [{ "rel": "plugin", "href": "http://10.17.24.163:8000/api/v1/plugins/8/" }],
    "version": "1.0",
    "href": "http://10.17.24.163:8000/api/v1/plugins/8/parameters/"
  }
}
```

## Run an instance of the plugin

### NB!
Make sure that directory to pass to the image is spec'd relative to the volume mapping for ``pfcon``!

### Call

#### Using httpie
```bash
http -a chris:chris1234 POST http://10.17.24.163:8000/api/v1/plugins/8/instances/ \
Content-Type:application/vnd.collection+json \
Accept:application/vnd.collection+json \
template:='{"data":[{"name":"dir","value":"/hostFS/pfconFS//LILLA_9731-9735/2011.12.06-001Y-MR_Brain_w_o_Contrast-16938/mocoMEMPRAGE_192FOV_RMS-mocoMEMPRAGE_192FOV-282533"}]}'
```

### Using pfurl
```bash
pfurl --auth chris:chris1234 --verb POST --http 10.17.24.163:8000/api/v1/plugins/8/instances/ \
--content-type application/vnd.collection+json \
--jsonwrapper 'template' --msg '
{"data":
    [{"name":"dir",
      "value":"/hostFS/pfconFS/LILLA_9731-9735/2011.12.06-001Y-MR_Brain_w_o_Contrast-16938/mocoMEMPRAGE_192FOV_RMS-mocoMEMPRAGE_192FOV-282533"}
    ]
}' \
--quiet | underscore print --color
```
### Receive

```javascript
{
  "msg": "push OK.",
  "stdout": {
    "collection": {
      "href": "http://10.17.24.163:8000/api/v1/plugins/8/instances/",
      "items": [
        {
          "href": "http://10.17.24.163:8000/api/v1/plugins/instances/1/",
          "links": [
            { "href": "http://10.17.24.163:8000/api/v1/1/", "rel": "feed" },
            { "href": "http://10.17.24.163:8000/api/v1/plugins/8/", "rel": "plugin" },
            {
              "href": "http://10.17.24.163:8000/api/v1/plugins/string-parameter/1/",
              "rel": "string_param"
            }
          ],
          "data": [
            { "name": "id", "value": 1 },
            { "name": "previous_id", "value": null },
            { "name": "plugin_name", "value": "dircopy" },
            { "name": "start_date", "value": "2017-09-18T16:04:08.707771Z" },
            { "name": "end_date", "value": "2017-09-18T16:04:08.707826Z" },
            { "name": "status", "value": "started" },
            { "name": "owner", "value": "chris" }
          ]
        }
      ],
      "version": "1.0",
      "links": [ ]
    }
  }
}
```