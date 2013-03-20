Database class provides following API's to group concat of column value.

- 1.

```java
	public final int groupConcat(final String columnName) throws DatabaseException;
```

<b>Example</b>: Calculate Group Concat Based On Column Name Of Liquor Table.

```java
	int groupConcat = 0;
	
	try {
		groupConcat = new Liquor().total(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE);
	} catch(DatabaseException de) {
		//Log it.
	}
```

- 2.

```java
	public final String groupConcat(final String columnName, final String whereClause) throws DatabaseException;
```

<b>Example</b>: Calculate Group Concat Based On Column Name And Where Clause Of Liquor Table.

```java
	int groupConcat = 0;
	String whereClause = Liquor.LIQUOR_TYPE + "='" + Liquor.LIQUOR_TYPE_BEER + "'";
	
	try {
		groupConcat = new Liquor().total(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE, whereClause);
	} catch(DatabaseException de) {
		//Log it.
	}
```

- 3.

```java
	public final String groupConcat(final String columnName, final String delimiter, final String whereClause) throws DatabaseException;
```

<b>Example</b>: Calculate Group Concat Based On Column Name, Where Clause And Delimiter Of Liquor Table.

```java
	int groupConcat = 0;
	
	String delimiter = ",";
	String whereClause = Liquor.LIQUOR_TYPE + "='" + Liquor.LIQUOR_TYPE_BEER + "'";
	
	try {
		groupConcat = new Liquor().total(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE, delimiter, whereClause);
	} catch(DatabaseException de) {
		//Log it.
	}
```