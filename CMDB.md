# CMDB

CMDB stands for configuration management database, that is a database of configuration items.

## Implementation

### General Catalog

A controlled vocabulary. See https://github.com/RotherOSS/GeneralCatalog/. Tables _general_catalog_ and _general_catalog_preferences_

### ITSM Core

See https://github.com/RotherOSS/ITSMCore. Table _cip_allocate_ .

### ITSM Configuration Management

See https://github.com/RotherOSS/ITSMConfigurationManagement. Table _configitem_ , _configitem_definition_ ,_configitem_version_, _configitem_counter_, _configitem_history_type_, _configitem_history_ 

### Dependencies between configuration items

Linking is done with the OTOBO core tables _link_type_, _link_state_, _link_object_, _link_relation_.

Additionally there are object specific event handlers that are called during linking.

In OTRS 7 there are CI References. Are the same tables used there?

## Other implementations of CMDBs

### i-doit

- <https://www.i-doit.com/i-doit/>
- Some sources claimed that i-doit is open source, but <https://kb.i-doit.com/display/de/Lizenz+einspielen>
- Database schema: https://kb.i-doit.com/display/de/Datenbank-Modell 
  - generic tables for categories but also some very specific tables
  - that is good for type safety, and might have good performance
  - but OTOBO aims to be more generic, no 'CREATE TABLE' for new categories

### BMC Helix CMDB

- https://www.bmc.com/it-solutions/bmc-helix-cmdb.html
- https://docs.bmc.com/docs/ac1911/cmdb-architecture-896324863.html
- I like emphasis on federation and data reconciliation

### iTop

- https://de.wikipedia.org/wiki/ITop
- https://www.combodo.com/itop-193
- finally with code on Github: https://github.com/Combodo/iTop
- database tables seem to be generated from metadata of classes
- reminds me a bit of OTOBO
- has an object query language: https://www.itophub.io/wiki/page?id=latest%3Aoql%3Astart/

### Ralph

- https://ralph.allegro.tech/
- https://github.com/allegro/ralph/
- Database schema presumably created from class metadata

### CMDBBuild

- https://www.cmdbuild.org/en
- https://github.com/jzinedine/CMDBuild
- https://www.cmdbuild.org/en/project/features/database-modeling
- looks nice too
- seems to be another dynamic database schema

### Others

- Snipe-IT https://snipeitapp.com/
- DATAGERRY https://datagerry.com/
- ServiceNow https://www.servicenow.com/products/servicenow-platform/configuration-management-database.html

## Standards

- https://en.wikipedia.org/wiki/Common_Information_Model_(computing)
- Talk to other systems. See https://www.dmtf.org/standards/cmdbf

## Ideas

### direct linking of configuration items

The SQL could become less dynamic.

### loader classes for syncing

### DBIx::Class

- in case dynamic tables are wanted

### REST Interface

Sprinkle in some OpenAPI

### GIS

### RDF

Going semantic would break with tradition.
