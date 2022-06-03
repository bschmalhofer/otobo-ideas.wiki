# Intro

Entities like tickets, articles, customers, and customer users can hold an ordered flat list of dynamic fields. A dynamic field has a name, a type, some configuration, and a value. Is there a display name?. The list is has a default ordering.

Configuration item can also hold annotation. The differences to dynamic fields are:

* different type declaration
* annotations can be nested

It would be nice to combine these features.
 
# Present state

## XML storage

XML storage is used for storing the stats configuration and the CI annotation. The stored data structure is a XMLHash.
A XMLHash is a list of undefs and hashrefs. The values of the hashrefs are either strings or other XMLHashes. undefs are used
primarily as the first element of a XMLHash in order to allow for indexes starting at 1.

## CI Annotation in XML storage

A subset of XMLHashes where only the key **Content** has a string value. For storing CI annotation we need a reference to the root and for each annotation attribute:

- name
- type
- reference to the parent
- sequence id per name an parent

## Schema of CI annotation

Everything needed for consistency checking, creation, editing, search. 

### Set of dynamic fields

## Features

## Implementation
