```java
	public final Iterator<String> getUniqueFields() throws DatabaseException;
```

## Example: Get All Column Names Which Are Marked As Unique.

```java
	Iterator<String> uniqueFields = null;
	try {
		uniqueFields = new Liquor().getUniqueFields();
	} catch(DatabaseException de) {
		//Log it.
	}
```