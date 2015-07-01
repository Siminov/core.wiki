## Select

Database class provides following API's to fetch tuples from table.

### 1. Select API

###### Android API: Select

```java

    public ISelect select() throws DatabaseException;

```

- _**ISelect**_: Exposes API's to provide information based on which tuples will be fetched from table.

```java

    public interface ISelect {

	public ISelect distinct();
	
	public ISelectClause where(String column);
	
	public ISelect whereClause(String whereClause);
	
	public ISelectClause and(String column);
	
	public ISelectClause or(String column);
	
	public ISelect orderBy(String...columns);
	
	public ISelect ascendingOrderBy(String...columns);
	
	public ISelect descendingOrderBy(String...columns);

	public ISelect limit(int limit);
	
	public ISelect groupBy(String...columns);
	
	public ISelectClause having(String column);
	
	public ISelect havingClause(String havingClause);
	
	public ISelect columns(String...columns);
	
	public Object[] execute() throws DatabaseException;
	
    }

```

- _**ISelectClause**_: Exposes API's to provide condition to where clause based on which tuples will be fetched from table.

```java

    public interface ISelectClause {

	public ISelect equalTo(String value);

	public ISelect notEqualTo(String value);
	
	public ISelect greaterThan(String value);
	
	public ISelect greaterThanEqual(String value);
	
	public ISelect lessThan(String value);
	
	public ISelect lessThanEqual(String value);
	
	public ISelect between(String start, String end);
	
	public ISelect like(String like);
	
	public ISelect in(String...values);
	
    }

```

***
### Example:  Select Liquor Where Type Equal To Rum.

```java

LiquorBrand[] liquorBrands = new LiquorBrand().select()
				.where(LiquorBrand.LIQUOR_TYPE).equalTo(liquorType)
				.execute();
```
## 2. Select Manually API

```java
	public Object[] select(String query) throws DatabaseException;
```


### Example: Select liquor where type equal to RUM.

```java
       String query = "SELECT * FROM LIQUOR";
	
	Liquor[] liquors = null;
	try {
		liquors = new Liquor().select(query);
	} catch(DatabaseException de) {
		//Log it.
	}

```