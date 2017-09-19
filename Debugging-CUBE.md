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
```

The ``storeBase`` will be used by ``pfioh`` and ``pman`` and simulates the remote FS. The ``pfconFS`` and ``/usr/users`` simulates the local and CUBE DB trees.