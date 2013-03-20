```java
	public final DatabaseDescriptor getDatabaseDescriptor() throws DatabaseException;
```

<b>Example</b>: Get Database Descriptor Object Which Contain Liquor Table.

```java
	try {
		DatabaseDescriptor databaseDescriptor = new Liquor().getDatabaseDescriptor();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```