```java
	public final Map<String, Object> getColumnValues() throws DatabaseException;
```

## Example: Get All Column Values Of Liquor Object.

```java
	Map<String, Object> values = null;
	try {
		values = new Liquor().getColumnValues();
	} catch(DatabaseException de) {
		//Log it.
	}
```