```java
	public final DatabaseMappingDescriptor getDatabaseMappingDescriptor() throws DatabaseException;
```

## Example: Get Database Mapping Descriptor Object Related To Liquor Table.

```java
	DatabaseMappingDescriptor databaseMappingDescriptor = null;
	try {
		databaseMappingDescriptor = new Liquor().getDatabaseMappingDescriptor();
	} catch(DatabaseException de) {
		//Log it.
	}
```