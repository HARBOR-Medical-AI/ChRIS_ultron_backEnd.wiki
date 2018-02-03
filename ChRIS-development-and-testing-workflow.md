# ChRIS development and testing

## Abstract

This page describes how to quickly get the set of services comprising the backend up and running for development and how to run the automated tests.

## Preconditions

### Currently tested platforms
* ``Docker 17.04.0+``
* ``Docker Compose 1.10.0+``
* ``Ubuntu (16.04/17.04/17.10) and MAC OS X 10.11+``

### Containerized data/processing services:

* ``pfcon``
* ``pfioh``
* ``pman``

### Backend user

At least one user with name/password combination as

* ``chris``/``chris1234``

must be created when prompted to by the following make script

## Instantiate CUBE

Start CUBE from the repository source directory by running the make bash script

```bash
./docker-make-chris_dev.sh
```
All the steps performed by the above script are properly documented in the script itself. 

After running this script all the automated tests should have successfully run and a Django development server should be running in interactive mode in this terminal.

## Rerun automated tests after modifying source code

Open another terminal and run 
```bash
docker ps
```
Find out from the previous output the name of the container running the Django server in interactive mode (usually *chrisultronbackend_chris_dev_run_1*) and run the Unit tests and Integration tests within that container. For instance to run only the Unit tests:

```bash
docker exec -it chrisultronbackend_chris_dev_run_1 python manage.py test --exclude-tag integration
```

To run only the Integration tests:

```bash
docker exec -it chrisultronbackend_chris_dev_run_1 python manage.py test --tag integration
```

To run only the Integration tests if the environment has not been restarted in interactive mode (usual for debugging when the make script has been passed a ``-i``:

```bash
docker exec -it chrisultronbackend_chris_dev_1 python manage.py test --tag integration
```


To run all the tests:

```bash
docker exec -it chrisultronbackend_chris_dev_run_1 python manage.py test 
```

After running the Integration tests the ./FS/remote directory **must** be empty otherwise it means some error has occurred and you should manually empty it.

## Check code coverage of the automated tests
Make sure the **chris_backend/** dir is world writable. Then type:

```bash
docker exec -it chrisultronbackend_chris_dev_run_1 coverage run --source=feeds,plugins,uploadedfiles,users manage.py test
docker exec -it chrisultronbackend_chris_dev_run_1 coverage report
```