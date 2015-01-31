The Ada Database Objects is an [http://en.wikipedia.org/wiki/Object-relational_mapping Object Relational Mapping] for the Ada05 programming language.  It allows to map database
objects into Ada records and access databases content easily.

The ORM uses an XML mapping file or a UML model, a code generator and a runtime library for the implementation.  It provides a database driver for [http://www.mysql.com/ MySQL]
and [http://www.sqlite.org/ SQLite].

# NEWS

Version 1.0.1 released on Jul 2014 is available http://download.vacs.fr/ada-ado/ada-ado-1.0.1.tar.gz

  * Fix minor configuration issue with GNAT 2014

Version 1.0 released on Apr 2014 is available http://download.vacs.fr/ada-ado/ada-ado-1.0.0.tar.gz

  * Support to load query results in Ada bean datasets
  * Added support to load dynamic database drivers
  * Port on FreeBSD
  * Support for the creation of Debian packages

[[NEWS Older news]]

## Tutorial

  * [http://code.google.com/p/ada-ado/wiki/UsingADO Using ADO]
  * [SimpleMappingExample Simple Mapping Example]
  * [QueryMapping Query Mapping]

## Links

This project relies on:

  * [Ada Util Library](https://github.com/stcarrez/ada-util/wiki)
  * [Dynamo](https://github.com/stcarrez/dynamo/wiki)