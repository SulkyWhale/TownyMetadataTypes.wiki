Version 2.0.0 marked a major point in development of TownyMetadataTypes, because it allowed JAR minimisation so unused classes could be removed to make smaller final artefacts that only contain what they require.

To accommodate this change, some structural changes had to be made to the API. This guide goes through all of them and how to update to use the new methods of the API.

## Registering Custom Metadata Types

The method name changed from `registerDeserializer` to `registerDataField` and the String typeID parameter gets replaced with the class of the custom metadata field type to be initialized. TownyMetadataTypes is not longer a singleton and the methods can be accessed statically because initialization of the class is not longer required.

Before:

```java
TownyMetadataTypes.getInstance().registerDeserializer(StringListDataField.typeID());
```

After:

```java
TownyMetadataTypes.registerDataField(StringListDataField.class);
```

