Database class provides following API's to fetch tuples from table.

## 1. Select API

```java
	public ISelect select() throws DatabaseException;
```

- _**ISelect**_: Exposes API's to provide information based on which tuples will be fetched from table.

```java

public interface ISelect {

	/**
	 * Used to specify DISTINCT condition.
	 * @return ISelect Interface.
	 */
	public ISelect distinct();
	
	/**
	 * Column name of which condition will be specified.
	 * @param column Name of column.
	 * @return ISelectClause Interface.
	 */
	public ISelectClause where(String column);
	
	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param whereClause Manually created where clause.
	 * @return ISelect Interface.
	 */
	public ISelect whereClause(String whereClause);
	
	/**
	 * Used to specify AND condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return ISelectClause Interface.
	 */
	public ISelectClause and(String column);
	
	/**
	 * Used to specify OR condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return ISelectClause Interface.
	 */
	public ISelectClause or(String column);
	
	/**
	 * Used to specify ORDER BY keyword to sort the result-set.
	 * @param columns Name of columns which need to be sorted.
	 * @return ISelect Interface.
	 */
	public ISelect orderBy(String...columns);
	
	/**
	 * Used to specify ORDER BY ASC keyword to sort the result-set in ascending order.
	 * @param columns Name of columns which need to be sorted.
	 * @return ISelect Interface.
	 */
	public ISelect ascendingOrderBy(String...columns);
	
	/**
	 * Used to specify ORDER BY DESC keyword to sort the result-set in descending order.
	 * @param columns Name of columns which need to be sorted.
	 * @return ISelect Interface.
	 */
	public ISelect descendingOrderBy(String...columns);

	/**
	 * Used to specify the range of data need to fetch from table.
	 * @param limit LIMIT of data.
	 * @return ISelect Interface.
	 */
	public ISelect limit(int limit);
	
	/**
	 * Used to specify GROUP BY statement in conjunction with the aggregate functions to group the result-set by one or more columns.
	 * @param columns Name of columns.
	 * @return ISelect Interface.
	 */
	public ISelect groupBy(String...columns);
	
	/**
	 * Used to specify HAVING clause to SQL because the WHERE keyword could not be used with aggregate functions.
	 * @param column Name of column on which condition need to be applied.
	 * @return ISelectClause Interface.
	 */
	public ISelectClause having(String column);
	
	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param havingClause Where clause.
	 * @return ISelect Interface.
	 */
	public ISelect havingClause(String havingClause);
	
	/**
	 * Used to provide name of columns only for which data will be fetched.
	 * @param column Name of columns.
	 * @return ISelect Interface.
	 */
	public ISelect columns(String...columns);
	
	/**
	 * Used to get tuples, this method should be called in last to get tuples from table.
	 * @return Return array of model objects.
	 * @throws DatabaseException Throws exception if any error occur while getting tuples from table. 
	 */
	public Object[] execute() throws DatabaseException;
	
}

```

- _**ISelectClause**_: Exposes API's to provide condition to where clause based on which tuples will be fetched from table.

```java
public interface ISelectClause {

	/**
	 * Used to specify EQUAL TO (=) condition.
	 * @param value Value for which EQUAL TO (=) condition will be applied.
	 * @return ISelect Interface.
	 */
	public ISelect equalTo(String value);

	/**
	 * Used to specify NOT EQUAL TO (!=) condition.
	 * @param value Value for which NOT EQUAL TO (=) condition will be applied.
	 * @return ISelect Interface.
	 */
	public ISelect notEqualTo(String value);
	
	/**
	 * Used to specify GREATER THAN (>) condition.
	 * @param value Value for while GREATER THAN (>) condition will be specified.
	 * @return ISelect Interface.
	 */
	public ISelect greaterThan(String value);
	
	/**
	 * Used to specify GREATER THAN EQUAL (>=) condition.
	 * @param value Value for which GREATER THAN EQUAL (>=) condition will be specified.
	 * @return ISelect Interface.
	 */
	public ISelect greaterThanEqual(String value);
	
	/**
	 * Used to specify LESS THAN (<) condition.
	 * @param value Value for which LESS THAN (<) condition will be specified.
	 * @return ISelect Interface.
	 */
	public ISelect lessThan(String value);
	
	/**
	 * Used to specify LESS THAN EQUAL (<=) condition.
	 * @param value Value for which LESS THAN EQUAL (<=) condition will be specified.
	 * @return ISelect Interface.
	 */
	public ISelect lessThanEqual(String value);
	
	/**
	 * Used to specify BETWEEN condition.
	 * @param start Start Range.
	 * @param end End Range.
	 * @return ISelect Interface.
	 */
	public ISelect between(String start, String end);
	
	/**
	 * Used to specify LIKE condition.
	 * @param like LIKE condition.
	 * @return ISelect Interface.
	 */
	public ISelect like(String like);
	
	/**
	 * Used to specify IN condition.
	 * @param values Values for IN condition.
	 * @return ISelect Interface.
	 */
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