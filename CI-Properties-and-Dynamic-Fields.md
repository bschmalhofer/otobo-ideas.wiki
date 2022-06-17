# Introduction

In OTOBO, entities like tickets, articles, customers, and customer users can hold a ordered flat list of properties.
A property has a name, a type, a value, and maybe additional info like a display name. An ordered list is a special case of an ordered [tree](https://en.wikipedia.org/wiki/Tree_(data_structure)). In this context a property is referred to as a dynamic field.

Configuration items can have nested data structure that contains properties. The differences to the afore mentioned property lists are:

* different type declaration
* the ordered tree can have nesting depth greater one

It would be nice to combine these features.
 
# Present state

## XML storage

The table `xml_storage` and the Perl module `Kernel::System::XML` are used for storing the stats configuration and the CI annotation.
The stored data structure is a `XMLHash`.
A `XMLHash` is a list of undefs and hashrefs. The values of the hashrefs are either strings or other XMLHashes. undefs are used
primarily as the first element of a XMLHash in order to allow for indexes starting at 1. Thus XMLHashes are like ordered trees.
They would be real ordered trees if the keys holding an arrayref were really sub elements.

The table attribute `xml_storage.xml_content_key` holds a path to the value in a nested Perl data structure. Searching is done 
with `LIKE` searches. There is no indexing of specific content_keys.

## CI Property tree in XML storage

A subset of XMLHashes where only the key **Content** has a string value. For storing CI annotation we need a reference to the root and for each property:

- name
- type
- reference to the parent or materialized path or an interval
- maybe payload as key value pairs
- sequence id per name an parent

TODO: Does it make sense to switch to DAGs? Might be useful for versioning config items, where there are usually only small changes.

## Schema of CI property tree

Everything needed for consistency checking, creation, editing, search. Something like JSON Forms https://jsonforms.io, or https://ui-schema.bemit.codes/ or one of https://json-schema.org/implementations.html#web-ui-generation.

TODO: Look at JSON-Schema and JSON-LD. The JSON schema would describe the complete tree structure, not only the real data.

# How to store an ordered tree in the database

The three standard approaches are:

* adjacency list
- materialized path
- nested set

These are nicely explained in https://railsware.com/blog/storing-tree-structures-in-the-rdbms/.

Other options are:

* nested intervals, see https://arxiv.org/pdf/cs/0402051.pdf
* matrix encoding, see https://vadimtropashko.files.wordpress.com/2011/07/ch5.pdf

There are also:

* closure tables
* PostgreSQL has ltree for supporting materialized paths

The best approach for general trees might recursive common table expressions. See https://mariadb.com/kb/en/recursive-common-table-expressions-overview/. Is there a CPAN tree module that uses recursive CTEs ? https://metacpan.org/pod/SQL::Abstract::More does provide `with_recursive()`.

Using materialized paths is an option too. That is what is basically used in the table **xml_storage** already. 
Maybe add the depth as a generated column.

## MongoDB

Yet another option: Using MariaDB CONNECT for connecting to MongoDB.
## JSON-LD

Linked data, https://json-ld.org/, is the preferred approach.

## RDF

Working only with triplets seem to be awkward. Only know if from knowledge discovery.

## CIM

It would be an option to support CIM, the common information model.

# Reading List

* https://arxiv.org/pdf/cs/0402051.pdf
* https://stackoverflow.com/questions/192220/what-is-the-most-efficient-elegant-way-to-parse-a-flat-table-into-a-tree
* http://ceur-ws.org/Vol-1145/paper8.pdf
* https://www.essentialsql.com/introduction-common-table-expressions-ctes/
* https://learnsql.com/blog/do-it-in-sql-recursive-tree-traversal/
* https://www.sitepoint.com/hierarchical-data-database/
* https://www.sitepoint.com/hierarchical-data-database-2/
* https://db.in.tum.de/~teubnerj/publications/diss.pdf
* https://en.wikipedia.org/wiki/FLWOR
* https://medium.com/@spybugg/storing-and-retrieving-tree-structures-in-relational-databases-using-python-django-7480f40c24b
* https://www.quora.com/Why-not-use-relational-databases-to-store-JSON-data-like-a-primary-key-field-and-a-BLOB-field-for-JSON-data-in-a-MySQL-table-instead-of-using-NoSQL-databases-MongoDB-etc
* https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.681.3347&rep=rep1&type=pdf&utm_source=pocket_mylist
* https://railsware.com/blog/storing-tree-structures-in-the-rdbms/?utm_source=pocket_mylist
* https://softeng.oicr.on.ca/junjun_zhang/2017/09/28/dag-db-with-version-control-in-elasticsearch/
* https://dl.gi.de/handle/20.500.12116/13890
* https://lup.lub.lu.se/luur/download?func=downloadFile&recordOId=9024876&fileOId=9024877
* https://mariadb.com/kb/en/oqgraph-overview/
* https://docs.google.com/presentation/d/1bXyuDK6VWH4_ZntTK-ZZ_Svsb37GgKVMKchwVTpN9RI/pub?start=false&loop=false#slide=id.i99

# Relevant CPAN modules

* https://metacpan.org/pod/DBIx::Tree
* https://metacpan.org/dist/DBIx-Class-Tree-Mobius/view/lib/DBIx/Class/Tree/Mobius.pm
* https://metacpan.org/pod/Tree::DAG_Node::Persist
* https://metacpan.org/pod/Parse::Taxonomy
* https://metacpan.org/pod/DBIx::Tree::MaterializedPath