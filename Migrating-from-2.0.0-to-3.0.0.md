Version 3.0.0 marks a shift in the project's direction to also include migrations for data field types, broadening its focus from just providing custom metadata types. This change allows for easier adoption of this library for projects that created their own custom meta data types specifically for that project. It also opens many other possibilities for migrations that previously would not have been attempted due to their perceived complexity to implement for a project where managing Towny metadata was not a priority.

This change caused for the namespaces for the old functionality of registering the custom metadata types to be changed to accommodate this change regarding the direction of the project. This guide goes through the changes and how to update to use the new methods of the API.

## Registering Custom Metadata Types

The class for registering custom metadata types has been renamed from `TownyMetadataTypes` to `CustomDataFieldRegistrar` and has moved from the package of `io.github.sulkywhale.townymetadatatypes` to `io.github.sulkywhale.townymetadatatypes.customdatatypes`.

Before:
```java
TownyMetadataTypes.registerDataField(StringListDataField.class);
```

After:
```java
CustomDataFieldRegistrar.registerDataField(StringListDataField.class);
```