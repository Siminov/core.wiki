Database class provides following API's to delete tuples from table.

- 1.

```java
	public final void delete() throws DatabaseException { }
```

<b>Example</b>: Delete All Tuples Of Liquor Table

```java
	Liquor beer = new Liquor();
	beer.setLiquorType(Liquor.LIQUOR_TYPE_BEER);
	beer.setDescription(applicationContext.getString(R.string.beer_description));
	beer.setHistory(applicationContext.getString(R.string.beer_history));
	beer.setLink(applicationContext.getString(R.string.beer_link));
	beer.setAlcholContent(applicationContext.getString(R.string.beer_alchol_content));
  
	try {
		beer.delete();
	} catch(DatabaseException de) {
		//Log it.
	}
```

- 2.

```java
	public final void delete(final String whereClause) throws DatabaseException { }
```

<b>Example</b>: 

```java

	String whereClause = Liquor.LIQUOR_TYPE + "='" + Liquor.LIQUOR_TYPE_BEER + "'";
  
	try {
		new Liquor().delete(whereClause);
	} catch(DatabaseException de) {
		//Log it.
	}


	OR

	try {
		new Liquor().delete("");
	} catch(DatabaseException de) {
		//Log it.
	}
```

> <b>Note</b>
> - Passing null or empty string as where clause will delete all tuples present in that particular table.

 