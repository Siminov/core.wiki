```java
	public final Map<String, String> getColumnTypes() throws DatabaseException;
```

## Example: Get All Column Types Of Liquor Table.

```java
	Map<String, String> columnTypes = null;
	try {
		columnTypes = new Liquor().getColumnTypes();
	} catch(DatabaseException de) {
		//Log it.
	}
```