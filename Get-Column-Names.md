```java
	public final Iterator<String> getColumnNames() throws DatabaseException;
```

## Example: Get All Column Names Of Liquor Table.

```java
	String[] columnNames = null;
	try {
		columnNames = new Liquor().getColumnNames();
	} catch(DatabaseException de) {
		//Log it.
	}
```