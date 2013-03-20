Database class provides following API's to fetch data.

## 1. Fetch all tuples from table

```java
	public final Object[] fetch() throws DatabaseException;
```

<b>Example</b>: Fetch all tuples from table

```java
	Liquor[] liquors = null;
	try {
		liquors = new Liquor().fetch();
	} catch(DatabaseException de) {
		//Log it.
	}
```

## 2. Fetch all tuples from table, but specific column names 

```java
	public final Object[] fetch(final Iterator<String> columnNames) throws DatabaseException;
```

<b>Example</b>

```java
	String[] columnNames = { Liquor.LIQUOR_TYPE };
 			
	Liquor[] liquors = null;
	try {
		liquors = new Liquor().fetch(columnNames);
	} catch(DatabaseException de) {
		//Log it.
	}
```

## 3. Fetch tuples based on where clause

```java
	public final Object[] fetch(final String whereClause) throws DatabaseException;
```

<b>Example</b>

```java
	String whereClause = Liquor.LIQUOR_BRAND + "='" + Liquor.LIQUOR_TYPE_BEER + "'";
	
	Liquor[] liquors = null;
	try {
		liquors = new Liquor().fetch(whereClause);
	} catch(DatabaseException de) {
		//Log it.
	}
```

## 4. Fetch tuples based on where clause, but only specified column names

```java
	public final Object[] fetch(final String whereClause, final Iterator<String> columnNames) throws DatabaseException;
```

<b>Example</b>

```java
	String[] columnNames = { Liquor.LIQUOR_TYPE };
	String whereClause = Liquor.LIQUOR_TYPE + "='" + Liquor.LIQUOR_TYPE_BEER + "'";
	
	Liquor[] liquors = null;
	try {
		liquors = new Beer().fetch(columnNames, whereClause);
	} catch(DatabaseException de) {
		//Log it.
	}
```

## 5. Fetch tuples based on where clause, column names, and group them

```java
	public final Object[] fetch(final String whereClause, final Iterator<String> columnNames, final Iterator<String> groupBy) throws DatabaseException;
```

<b>Example</b>

```java
	String[] columnNames = { Liquor.LIQUOR_TYPE };
	String whereClause = Liquor.LIQUOR_TYPE + "='" + Liquor.LIQUOR_TYPE_BEER + "'";
	String[] groupBy = { Liquor.LIQUOR_TYPE };
	
	Liquor[] liquors = null;
	try {
		liquors = new Liquor().fetch(columnNames, whereClause, groupBy);
	} catch(DatabaseException de) {
		//Log it.
	}
```

## 6. Fetch tuples based on where clause, column names, and group them based on having clause

```java
	public final Object[] fetch(final String whereClause, final Iterator<String> columnNames, final Iterator<String> groupBy, final String having) throws DatabaseException;
```

<b>Example</b>

```java
	String[] columnNames = { Liquor.LIQUOR_TYPE };
	String whereClause = Liquor.LIQUOR_TYPE + "='" + Liquor.LIQUOR_TYPE_BEER + "'";
	String[] groupBy = { Liquor.LIQUOR_TYPE };
	String having = SUM(Liquor.COLUMN_NAME_WHICH_CONTAINS_NUMBRIC_VALUE) > 1000;
	
	Liquor[] liquors = null;
	try {
		liquors = new Liquor().fetch(columnNames, whereClause, groupBy, having);
	} catch(DatabaseException de) {
		//Log it.
	}
```

## 7. Fetch tuples based on where clause, column names, group by, having, and arrange them based on order

```java
	public final Object[] fetch(final String whereClause, final Iterator<String> columnNames, final Iterator<String> groupBy, final String having, final Iterator<String> orderBy) throws DatabaseException;
```

<b>Example</b>

```java
	String[] columnNames = { Liquor.LIQUOR_TYPE };
	String whereClause = Liquor.LIQUOR_TYPE + "='" + Liquor.LIQUOR_TYPE_BEER + "'";
	String[] groupBy = { Liquor.LIQUOR_TYPE };
	String having = SUM(Liquor.COLUMN_NAME_WHICH_CONTAINS_NUMBRIC_VALUE) > 1000;
	String[] orderBy = { Liquor.LIQUOR_TYPE };
	
	Liquor[] liquors = null;
	try {
		liquors = new Liquor().fetch(columnNames, whereClause, groupBy, having, orderBy);
	} catch(DatabaseException de) {
		//Log it.
	}
```

## 8. Fetch tuples based on where clause, column names, group by, having, order by, and set limit

```java
	public final Object[] fetch(final String whereClause, final Iterator<String> columnNames, final Iterator<String> groupBy, final String having, final Iterator<String> orderBy, final String limit) throws DatabaseException;
```

<b>Example</b>

```java
	String[] columnNames = { Liquor.LIQUOR_TYPE };
	String whereClause = Liquor.LIQUOR_TYPE + "='" + Liquor.LIQUOR_TYPE_BEER + "'";
	String[] groupBy = { Liquor.LIQUOR_TYPE };
	String having = SUM(Liquor.COLUMN_NAME_WHICH_CONTAINS_NUMBRIC_VALUE) > 1000;
	String[] orderBy = { Liquor.LIQUOR_TYPE };
	String limit = "10";
	
	Liquor[] liquors = null;
	try {
		liquors = new Liquor().fetch(columnNames, whereClause, groupBy, having, orderBy, limit);
	} catch(DatabaseException de) {
		//Log it.
	}
```

## 9. Fetch tuples based on manually providing query

```java
	public final Object[] fetchManual(final String query) throws DatabaseException;
```

<b>Example</b>

```java
	String query = "SELECT * FROM LIQUOR";
	
	Liquor[] liquors = null;
	try {
		liquors = new Liquor().fetchManual(query);
	} catch(DatabaseException de) {
		//Log it.
	}
```

