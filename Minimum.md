Database class provides following API's to minimum of column value.

- 1.

```java
	public final int min(final String columnName) throws DatabaseException;
```

<b>Example</b>: Calculate Minimum Based On Column Name Of Liquor Table.

```java
	int minimum = 0;
	
	try {
		minimum = new Liquor().min(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE);
	} catch(DatabaseException de) {
		//Log it.
	}
```

- 2.

```java
	public final int min(final String columnName, final String groupBy) throws DatabaseException;
```

<b>Example</b>: 

```java
	int minimum = 0;
	String groupBy = Liquor.GROUP_BY_COLUMN_NAME;
	
	try {
		minimum = new Liquor().max(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE, gropuBy);
	} catch(DatabaseException de) {
		//Log it.
	}
```
