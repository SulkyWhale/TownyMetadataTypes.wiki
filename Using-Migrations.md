This guide will focus on how to use the data field migrations added in version 3.0.0. Migrations may be used for any Towny metadata types including the ones from this project, built-in to Towny or any other custom types. All migrations should be registered in the `onEnabled` method of your plugin.

Some migrations require an instance of `DataFieldMigrator` in order to have a listener for when Towny has finished deserializing metadata which is required due to the possibility of using custom metadata types that need to be deserialized before any metadata can be migrated. Using a single instance of `DataFieldMigrator` is recommended if there are multiple migrations to be completed.

## Registering a type migration

Type migrations are used to convert metadata types that have the same underlying type, but a different `CustomDataField` class. It is most useful for converting custom data types made specifically for a project to the custom data types in this project to ease the burden of managing custom data types yourself for each project. The old deserializer of the custom data field type being migrated away from is still required for Towny to be able to be able to deserialize the type that is still stored in Towny's data.

Example usage:

```java
DataFieldMigrator.registerTypeMigration("myplugin_stringlistdf", new MyPluginStringListDFDeserializer());
```

You may first want to check whether a type migration is required for a specific key before registering a migration. This can be done like so:

```java
if (DataFieldMigrator.requiresTypeMigration("myplugin_grocerylist", "myplugin_stringlistdf")) {
    DataFieldMigrator.registerTypeMigration("myplugin_stringlistdf", new StringListDFDeserializer());
}
```

## Registering a key migration

Key migrations change the key used for metadata. They can be useful when new features are added and old keys might clash or have names that may be misleading for their new purpose.

Example usage:

```java
new DataFieldMigrator(this).registerKeyMigration("myplugin_oldkey", "myplugin_newkey", StringListDataField.class);
```

`this` refers to the plugin instance accessed from the `onEnabled` method in the class extending `JavaPlugin`.

To register the migration only if they old key is still in use, you can use the following code to register the migration conditionally:

```java
if (DataFieldMigrator.requiresKeyMigration("myplugin_oldkey")) {
    new DataFieldMigrator(this).registerKeyMigration("myplugin_oldkey", "myplugin_newkey", StringListDataField.class);
}
```

## Registering a value migration

Value migrations change the value of the metadata. They can be convenient for changing values across all metadata for a key.

Example usage:

```java
new DataFieldMigrator(this).registerValueMigration("myplugin_key", val -> 0, val -> val < 0, IntegerDataField.class);
```

`this` refers to the plugin instance accessed from the `onEnabled` method in the class extending `JavaPlugin`.

## Registering a type value migration

Type value migrations change the underlying value and type of `CustomDataField` being used. This can be useful to change the format that data is being stored in.

Example usage:

```java
new DataFieldMigrator(this).registerTypeValueMigration("myplugin_key", "townymetadatatypes_stringlistdf", new StringListDFDeserializer(), StringListDataField.class, StringDataField.class, list -> String.join(", ", list));
```