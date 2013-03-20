```java
	public final int total(final String columnName) throws DatabaseException;
```

## Example: Calculate Total Based On Column Name Of Liquor Table.

```java

	int total = 0;
	
	try {
		total = new Liquor().total(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE);
	} catch(DatabaseException de) {
		//Log it.
	}
```