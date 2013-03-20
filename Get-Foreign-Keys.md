```java
	public final Iterator<String> getForeignKeys() throws DatabaseException;
```

## Example: Get All Column Names Which Are Marked As Foreign Keys.

```java
	Iterator<String> foreignKeys = null;
	try {
		foreignKeys = new Liquor().getForeignKeys();
	} catch(DatabaseException de) {
		//Log it.
	}
```