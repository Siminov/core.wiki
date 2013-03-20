```java
	public final int avg(final String columnName) throws DatabaseException;
```

<b>Example</b>: Calculate Average Based On Column Name Of Liquor Table.

```java
	int average = 0;
	
	try {
		average = new Liquor().avg(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE);
	} catch(DatabaseException de) {
		//Log it.
	}
```