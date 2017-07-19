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

```bash
pfurl --auth chris:chris1234 --verb GET --raw --http 10.17.24.163:8000/api/v1/ --quiet | underscore print --color```