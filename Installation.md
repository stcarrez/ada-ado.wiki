## Post Installation

To build ADO, you will need:

* [Ada Util](https://github.com/stcarrez/ada-util)
* [XML/Ada](http://libre.adacore.com/libre/tools/xmlada/)

You should have installed either MySQL or SQLite before
running the configure script.  For Windows, please read
the file 'win32/README' that gives some installation hints.

### Database Driver Installation

The MySQL and SQLite development headers and runtime are necessary for building
the ADO driver.  The configure script will use them to enable the ADO drivers.

MySQL Development installation
```
      sudo apt-get install libmysqlclient-dev
```

SQLite Development installation
```
      sudo apt-get install libsqlite3-dev
```
For Windows, check [win32/README](win32/README.md) to install the libraries.

## Configuration and Build

Build with the following commands:
```
   ./configure
   make
```
The unit tests are built and executed using:
```
   make test
```
And unit tests are executed with:
```
   bin/ado_harness -config test-mysql.properties
```
or
```
   bin/ado_harness -config test-sqlite.properties
```

## Installation
The installation is done by running the `install` target:

```
   make install
```

If you want to install on a specific place, you can change the `prefix` and indicate the installation
direction as follows:

```
   make install prefix=/opt
```

