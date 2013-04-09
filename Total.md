Exposes API's to return total of all non-NULL values in the group. The non-standard total() function is provided as a convenient way to work around this design problem in the SQL language. The result of total() is always a floating point value.


```java
	public ITotal total() throws DatabaseException;
```

## ITotal

```java
public interface ITotal {

	/**
	 * Column name of which condition will be specified.
	 * @param column Name of column.
	 * @return ITotalClause Interface.
	 */
	public ITotalClause where(String column);
	
	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param whereClause Manually created where clause.
	 * @return ITotal Interface.
	 */
	public ITotal whereClause(String whereClause);
	
	/**
	 * Used to specify AND condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return ITotalClause Interface.
	 */
	public ITotalClause and(String column);
	
	/**
	 * Used to specify OR condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return ITotalClause Interface.
	 */
	public ITotalClause or(String column);

	/**
	 * Used to specify GROUP BY statement in conjunction with the aggregate functions to group the result-set by one or more columns.
	 * @param columns Name of columns.
	 * @return ITotal Interface.
	 */
	public ITotal groupBy(String...columns);
	
	/**
	 * Used to specify HAVING clause to SQL because the WHERE keyword could not be used with aggregate functions.
	 * @param column Name of column on which condition need to be applied.
	 * @return ITotalClause Interface.
	 */
	public ITotalClause having(String column);

	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param havingClause Where clause.
	 * @return ITotal Interface.
	 */
	public ITotal havingClause(String havingClause);
	
	/**
	 * Used to provide name of column for which total will be calculated.
	 * @param column Name of column.
	 * @return ITotal Interface.
	 */
	public ITotal column(String column);
	
	/**
	 * Used to get total, this method should be called in last to calculate total.
	 * @return Return total.
	 * @throws DatabaseException Throws exception if any error occur while calculating total. 
	 */
	public Object execute() throws DatabaseException;
	
}
```

## ITotalClause

```java
public interface ITotalClause {

	/**
	 * Used to specify EQUAL TO (=) condition.
	 * @param value Value for which EQUAL TO (=) condition will be applied.
	 * @return ITotal Interface.
	 */
	public ITotal equalTo(String value);

	/**
	 * Used to specify NOT EQUAL TO (!=) condition.
	 * @param value Value for which NOT EQUAL TO (=) condition will be applied.
	 * @return ITotal Interface.
	 */
	public ITotal notEqualTo(String value);
	
	/**
	 * Used to specify GREATER THAN (>) condition.
	 * @param value Value for while GREATER THAN (>) condition will be specified.
	 * @return ITotal Interface.
	 */
	public ITotal greaterThan(String value);
	
	/**
	 * Used to specify GREATER THAN EQUAL (>=) condition.
	 * @param value Value for which GREATER THAN EQUAL (>=) condition will be specified.
	 * @return ITotal Interface.
	 */
	public ITotal greaterThanEqual(String value);
	
	/**
	 * Used to specify LESS THAN (<) condition.
	 * @param value Value for which LESS THAN (<) condition will be specified.
	 * @return ITotal Interface.
	 */
	public ITotal lessThan(String value);
	
	/**
	 * Used to specify LESS THAN EQUAL (<=) condition.
	 * @param value Value for which LESS THAN EQUAL (<=) condition will be specified.
	 * @return ITotal Interface.
	 */
	public ITotal lessThanEqual(String value);
	
	/**
	 * Used to specify BETWEEN condition.
	 * @param start Start Range.
	 * @param end End Range.
	 * @return ITotal Interface.
	 */
	public ITotal between(String start, String end);
	
	/**
	 * Used to specify LIKE condition.
	 * @param like LIKE condition.
	 * @return ITotal Interface.
	 */
	public ITotal like(String like);
	
	/**
	 * Used to specify IN condition.
	 * @param values Values for IN condition.
	 * @return ITotal Interface.
	 */
	public ITotal in(String...values);
	
}
```

***

### Example: 

```java
	int total = 0;
	
	try {
		total = new Liquor().total()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();
		
	} catch(DatabaseException de) {
		//Log it.
	}
```