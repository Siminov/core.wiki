```java
	public final Iterator<String> getPrimaryKeys() throws DatabaseException;
```

## Example: Get All Primary Keys Of Liquor Table.

```java
	Iterator<String> primaryKeys = null;
	try {
		primaryKeys = new Liquor().getPrimeryKeys();
	} catch(DatabaseException de) {
		//Log it.
	}
```