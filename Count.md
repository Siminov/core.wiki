Exposes API's to get count of the number of times that X is not NULL in a group. The count(*) function (with no arguments) returns the total number of rows in the group.


```java
	public ICount count() throws DatabaseException;
```

## ICount 

```java
public interface ICount {

	/**
	 * Used to specify DISTINCT condition.
	 * @return ICount Interface.
	 */
	public ICount distinct();
	
	/**
	 * Column name of which condition will be specified.
	 * @param column Name of column.
	 * @return ICountClause Interface.
	 */
	public ICountClause where(String column);
	
	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param whereClause Manually created where clause.
	 * @return ICount Interface.
	 */
	public ICount whereClause(String whereClause);
	
	/**
	 * Used to specify AND condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return ICountClause Interface.
	 */
	public ICountClause and(String column);
	
	/**
	 * Used to specify OR condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return ICountClause Interface.
	 */
	public ICountClause or(String column);

	/**
	 * Used to specify GROUP BY statement in conjunction with the aggregate functions to group the result-set by one or more columns.
	 * @param columns Name of columns.
	 * @return ICount Interface.
	 */
	public ICount groupBy(String...columns);
	
	/**
	 * Used to specify HAVING clause to SQL because the WHERE keyword could not be used with aggregate functions.
	 * @param column Name of column on which condition need to be applied.
	 * @return ICountClause Interface.
	 */
	public ICountClause having(String column);

	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param havingClause Where clause.
	 * @return ICount Interface.
	 */
	public ICount havingClause(String havingClause);
	
	/**
	 * Used to provide name of column for which count will be calculated.
	 * @param column Name of column.
	 * @return ICount Interface.
	 */
	public ICount column(String column);
	
	/**
	 * Used to get count, this method should be called in last to calculate count.
	 * @return Return count.
	 * @throws DatabaseException Throws exception if any error occur while calculating count. 
	 */
	public Object execute() throws DatabaseException;
	
}

```

## ICountClause

```java
public interface ICountClause {

	/**
	 * Used to specify EQUAL TO (=) condition.
	 * @param value Value for which EQUAL TO (=) condition will be applied.
	 * @return ICount Interface.
	 */
	public ICount equalTo(String value);

	/**
	 * Used to specify NOT EQUAL TO (!=) condition.
	 * @param value Value for which NOT EQUAL TO (=) condition will be applied.
	 * @return ICount Interface.
	 */
	public ICount notEqualTo(String value);
	
	/**
	 * Used to specify GREATER THAN (>) condition.
	 * @param value Value for while GREATER THAN (>) condition will be specified.
	 * @return ICount Interface.
	 */
	public ICount greaterThan(String value);
	
	/**
	 * Used to specify GREATER THAN EQUAL (>=) condition.
	 * @param value Value for which GREATER THAN EQUAL (>=) condition will be specified.
	 * @return ICount Interface.
	 */
	public ICount greaterThanEqual(String value);
	
	/**
	 * Used to specify LESS THAN (<) condition.
	 * @param value Value for which LESS THAN (<) condition will be specified.
	 * @return ICount Interface.
	 */
	public ICount lessThan(String value);
	
	/**
	 * Used to specify LESS THAN EQUAL (<=) condition.
	 * @param value Value for which LESS THAN EQUAL (<=) condition will be specified.
	 * @return ICount Interface.
	 */
	public ICount lessThanEqual(String value);
	
	/**
	 * Used to specify BETWEEN condition.
	 * @param start Start Range.
	 * @param end End Range.
	 * @return ICount Interface.
	 */
	public ICount between(String start, String end);
	
	/**
	 * Used to specify LIKE condition.
	 * @param like LIKE condition.
	 * @return ICount Interface.
	 */
	public ICount like(String like);
	
	/**
	 * Used to specify IN condition.
	 * @param values Values for IN condition.
	 * @return ICount Interface.
	 */
	public ICount in(String...values);

}

```

***

### Example: Get count of liquors type equal to RUM.

```java
	int count = 0;
	
	try {
		count = new Liquor().count().
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();
		
	} catch(DatabaseException de) {
		//Log it.
	}
	
```