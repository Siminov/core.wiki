```java
	public final int sum(final String columnName) throws DatabaseException;
```

## Example: Calculate Sum Based On Column Name Of Liquor Table.

```java
	int sum = 0;
	
	try {
		sum = new Liquor().sum(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE);
	} catch(DatabaseException de) {
		//Log it.
	}
```