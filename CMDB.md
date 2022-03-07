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

## Ideas

### direct linking of configuration items

The SQL could become less dynamic.