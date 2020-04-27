# libnss-role

## Contents

* [Introduction](#introduction)
* [Quickstart](#quickstart)
  * [ALT Linux](#alt-linux)
* [Terminology](#terminology)
* [File Layout](#file-layout)
* [File Format](#file-format)
* [Architecture](#architecture)

* * *


## Introduction

`libnss-role` is NSS (Name Service Switch) library for UNIX/Linux OSes
which allows nesting of groups.


## Quickstart


### ALT Linux

Install package:

```
apt-get install libnss-role
```

Enable it in `/etc/nsswitch.conf`:

```
group: files role
```

Fill in the necessary roles for your users in `/etc/role`:

```
users: audio,video,camera
```


## Terminology

* **privilege** - existing or non-existing group which contains
  sub-groups.
* **role** - group from `/etc/group`.


## File Layout

* `/etc/role` - File containing list of privileges
* `/etc/role.d` - Catalog containig files like `/etc/role`. This may
  be used by OS package providers to install specific privileges
  with their packages.


## File Format

The file format is simple and looks like:

```
Domain Users:users
```


## Architecture

![Architecture](plantuml/svg/architecture.svg)
