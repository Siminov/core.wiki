Database class provides following API's to maximum of column value.

- 1. 

```java
	public final int max(final String columnName) throws DatabaseException;
```

<b>Example</b>: 
```java
	int maximum = 0;
	
	try {
		maximum = new Liquor().min(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE);
	} catch(DatabaseException de) {
		//Log it.
	}
```

- 2.

```java
	public final int max(final String columnName, final String groupBy) throws DatabaseException;
```

<b>Example</b>: 

```java
	int maximum = 0;
	String groupBy = Liquor.GROUP_BY_COLUMN_NAME;
	
	try {
		maximum = new Liquor().max(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE, gropuBy);
	} catch(DatabaseException de) {
		//Log it.
	}
```