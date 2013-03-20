```java
	public final String getTableName() throws DatabaseException;
```

## Example: Get Liquor Object Table Name.

```java
	String tableName = null;
	try {
		tableName = new Liquor().getTableName();
	} catch(DatabaseException de) {
		//Log it.
	}
```