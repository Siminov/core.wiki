Database class provides following API's to fetch tuples from table.

## 1. Select API

```java
	public IFetch select() throws DatabaseException;
```

- _**IFetch**_: Exposes API's to provide information based on which tuples will be fetched from table.

```java

public interface IFetch {

	/**
	 * Used to specify DISTINCT condition.
	 * @return ICount Interface.
	 */
	public IFetch distinct();
	
	/**
	 * Column name of which condition will be specified.
	 * @param column Name of column.
	 * @return IFetchClause Interface.
	 */
	public IFetchClause where(String column);
	
	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param whereClause Manually created where clause.
	 * @return IFetch Interface.
	 */
	public IFetch whereClause(String whereClause);
	
	/**
	 * Used to specify AND condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return IFetchClause Interface.
	 */
	public IFetchClause and(String column);
	
	/**
	 * Used to specify OR condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return IFetchClause Interface.
	 */
	public IFetchClause or(String column);
	
	/**
	 * Used to specify ORDER BY keyword to sort the result-set.
	 * @param columns Name of columns which need to be sorted.
	 * @return IFetch Interface.
	 */
	public IFetch orderBy(String...columns);
	
	/**
	 * Used to specify ORDER BY ASC keyword to sort the result-set in ascending order.
	 * @param columns Name of columns which need to be sorted.
	 * @return IFetch Interface.
	 */
	public IFetch ascendingOrderBy(String...columns);
	
	/**
	 * Used to specify ORDER BY DESC keyword to sort the result-set in descending order.
	 * @param columns Name of columns which need to be sorted.
	 * @return IFetch Interface.
	 */
	public IFetch descendingOrderBy(String...columns);

	/**
	 * Used to specify the range of data need to fetch from table.
	 * @param limit LIMIT of data.
	 * @return IFetch Interface.
	 */
	public IFetch limit(int limit);
	
	/**
	 * Used to specify GROUP BY statement in conjunction with the aggregate functions to group the result-set by one or more columns.
	 * @param columns Name of columns.
	 * @return IFetch Interface.
	 */
	public IFetch groupBy(String...columns);
	
	/**
	 * Used to specify HAVING clause to SQL because the WHERE keyword could not be used with aggregate functions.
	 * @param column Name of column on which condition need to be applied.
	 * @return IFetchClause Interface.
	 */
	public IFetchClause having(String column);
	
	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param havingClause Where clause.
	 * @return IFetch Interface.
	 */
	public IFetch havingClause(String havingClause);
	
	/**
	 * Used to provide name of columns only for which data will be fetched.
	 * @param column Name of columns.
	 * @return IFetch Interface.
	 */
	public IFetch columns(String...columns);
	
	/**
	 * Used to get tuples, this method should be called in last to get tuples from table.
	 * @return Return array of model objects.
	 * @throws DatabaseException Throws exception if any error occur while getting tuples from table. 
	 */
	public Object[] fetch() throws DatabaseException;
	
}

```

- _**IFetchClause**_: Exposes API's to provide condition to where clause based on which tuples will be fetched from table.

```java
public interface IFetchClause {

	/**
	 * Used to specify EQUAL TO (=) condition.
	 * @param value Value for which EQUAL TO (=) condition will be applied.
	 * @return IFetch Interface.
	 */
	public IFetch equalTo(String value);

	/**
	 * Used to specify NOT EQUAL TO (!=) condition.
	 * @param value Value for which NOT EQUAL TO (=) condition will be applied.
	 * @return IFetch Interface.
	 */
	public IFetch notEqualTo(String value);
	
	/**
	 * Used to specify GREATER THAN (>) condition.
	 * @param value Value for while GREATER THAN (>) condition will be specified.
	 * @return IFetch Interface.
	 */
	public IFetch greaterThan(String value);
	
	/**
	 * Used to specify GREATER THAN EQUAL (>=) condition.
	 * @param value Value for which GREATER THAN EQUAL (>=) condition will be specified.
	 * @return IFetch Interface.
	 */
	public IFetch greaterThanEqual(String value);
	
	/**
	 * Used to specify LESS THAN (<) condition.
	 * @param value Value for which LESS THAN (<) condition will be specified.
	 * @return IFetch Interface.
	 */
	public IFetch lessThan(String value);
	
	/**
	 * Used to specify LESS THAN EQUAL (<=) condition.
	 * @param value Value for which LESS THAN EQUAL (<=) condition will be specified.
	 * @return IFetch Interface.
	 */
	public IFetch lessThanEqual(String value);
	
	/**
	 * Used to specify BETWEEN condition.
	 * @param start Start Range.
	 * @param end End Range.
	 * @return IFetch Interface.
	 */
	public IFetch between(String start, String end);
	
	/**
	 * Used to specify LIKE condition.
	 * @param like LIKE condition.
	 * @return IFetch Interface.
	 */
	public IFetch like(String like);
	
	/**
	 * Used to specify IN condition.
	 * @param values Values for IN condition.
	 * @return IFetch Interface.
	 */
	public IFetch in(String...values);
	
}

```

***
### Example:  Select Liquor Where Type Equal To Rum.

```java

LiquorBrand[] liquorBrands = new LiquorBrand().select()
				.where(LiquorBrand.LIQUOR_TYPE).equalTo(liquorType)
				.fetch();
```
## 2. Select Manually API

```java
	public IFetch select(String query) throws DatabaseException;
```


### Example: Select Liquor Where Type Equal To RUM.

```java
        String query = "SELECT * FROM LIQUOR";
	
	Liquor[] liquors = null;
	try {
		liquors = new Liquor().select(query);
	} catch(DatabaseException de) {
		//Log it.
	}

```
