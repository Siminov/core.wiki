Database class provides following API's to get count.

- 1.

```java
	public final int count() throws DatabaseException;
```

<b>Example</b>: Calculate Count Based On Column Name Of Liquor Table.

```java
	int count = 0;
	
	try {
		count = new Liquor().count();
	} catch(DatabaseException de) {
		//Log it.
	}
```

- 2.

```java
	public final int count(final String whereClause) throws DatabaseException;
```

<b>Example</b>: Calculate Count Based On Column Name And Where Clause Of Liquor Table.

```java
	int count = 0;
	String whereClause = Liquor.LIQUOR_TYPE + "='" + Liquor.LIQUOR_TYPE_BEER + "'";
	
	try {
		count = new Liquor().count(whereClause);
	} catch(DatabaseException de) {
		//Log it.
	}
```