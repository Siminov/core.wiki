```java
	public final DatabaseMappingDescriptor getDatabaseMappingDescriptor() throws DatabaseException;
```

## Example: Get Database Mapping Descriptor Object Related To Liquor Table.

```java
	DatabaseMapping databaseMapping = null;
	try {
		databaseMapping = new Liquor().getDatabaseMapping();
	} catch(DatabaseException de) {
		//Log it.
	}
```