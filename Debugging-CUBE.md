# Debugging CUBE

## Abstract
This page documents a workflow that can be useful in debugging CUBE. Essentially, instructions on starting each core service directly (i.e. not in containers) is provided.

## Introduction
Due to the distributed and containerized nature of CUBE, debugging can be particularly difficult. The most effective method of debugging is to run the services non-containerized, but preserving the pattern of volume mounts using symbolic links in the host filesystem.

## Preconditions
### Volume linking
Create the following paths on the host FS:

```bash
mkdir -p /hostFS/storeBase
mkdir -p /hostFS/pfconFS
mkdir -p /usr/users
chmod 777 /hostFS/*
chmod 777 /usr/users
```

The ``storeBase`` will be used by ``pfioh`` and ``pman`` and simulates the remote FS. The ``pfconFS`` and ``/usr/users`` simulates the local and CUBE DB trees.

## Debug setup

The simplest way to debug is to open four terminals. Each terminal will be used to run a specific service. Typically from left to right the terminals should be anchored in the following source repositories:


| Terminal 1    | Terminal 2    | Terminal 3  | Terminal 4 |
| ------------- |:-------------:| -----------:| ----------:| 
| pfurl         | pfcon         | pfioh       | pman       |

## Run the services

| Terminal 1    | Terminal 2    | Terminal 3  | Terminal 4 |
| ------------- |:-------------:| -----------:| ----------:| 
| pfurl         | <tt>pfcon --forever --httpResponse</tt> | <tt>pfioh --forever --httpResponse --createDirsAsNeeded --storeBase /hostFS/storeBase</tt>       | <tt>pman --rawmdoe 1 --http --port 5010 --listeners 12</tt>       |
