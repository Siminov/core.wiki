Exposes API's to return sum of all non-NULL values in the group. If there are no non-NULL input rows then sum() returns NULL but total() returns 0.0. NULL is not normally a helpful result for the sum of no rows but the SQL standard requires it and most other SQL database engines implement sum() that way so SQLite does it in the same way in order to be compatible. The result of sum() is an integer value if all non-NULL inputs are integers. 


```java
	public ISum sum() throws DatabaseException;
```

## ISum

```java
public interface ISum {

	
	/**
	 * Column name of which condition will be specified.
	 * @param column Name of column.
	 * @return ISumClause Interface.
	 */
	public ISumClause where(String column);
	
	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param whereClause Manually created where clause.
	 * @return ISum Interface.
	 */
	public ISum whereClause(String whereClause);
	
	/**
	 * Used to specify AND condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return ISumClause Interface.
	 */
	public ISumClause and(String column);
	
	/**
	 * Used to specify OR condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return ISumClause Interface.
	 */
	public ISumClause or(String column);

	/**
	 * Used to specify GROUP BY statement in conjunction with the aggregate functions to group the result-set by one or more columns.
	 * @param columns Name of columns.
	 * @return ISum Interface.
	 */
	public ISum groupBy(String...columns);
	
	/**
	 * Used to specify HAVING clause to SQL because the WHERE keyword could not be used with aggregate functions.
	 * @param column Name of column on which condition need to be applied.
	 * @return ISumClause Interface.
	 */
	public ISumClause having(String column);

	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param havingClause Where clause.
	 * @return ISum Interface.
	 */
	public ISum havingClause(String havingClause);
	
	/**
	 * Used to provide name of column for which sum will be calculated.
	 * @param column Name of column.
	 * @return ISum Interface.
	 */
	public ISum column(String column);
	
	/**
	 * Used to get sum, this method should be called in last to calculate sum.
	 * @return Return sum.
	 * @throws DatabaseException Throws exception if any error occur while calculating sum. 
	 */
	public Object execute() throws DatabaseException;

}
```

## ISumClause

```java
public interface ISumClause {

	/**
	 * Used to specify EQUAL TO (=) condition.
	 * @param value Value for which EQUAL TO (=) condition will be applied.
	 * @return ISum Interface.
	 */
	public ISum equalTo(String value);

	/**
	 * Used to specify NOT EQUAL TO (!=) condition.
	 * @param value Value for which NOT EQUAL TO (=) condition will be applied.
	 * @return ISum Interface.
	 */
	public ISum notEqualTo(String value);
	
	/**
	 * Used to specify GREATER THAN (>) condition.
	 * @param value Value for while GREATER THAN (>) condition will be specified.
	 * @return ISum Interface.
	 */
	public ISum greaterThan(String value);
	
	/**
	 * Used to specify GREATER THAN EQUAL (>=) condition.
	 * @param value Value for which GREATER THAN EQUAL (>=) condition will be specified.
	 * @return ISum Interface.
	 */
	public ISum greaterThanEqual(String value);
	
	/**
	 * Used to specify LESS THAN (<) condition.
	 * @param value Value for which LESS THAN (<) condition will be specified.
	 * @return ISum Interface.
	 */
	public ISum lessThan(String value);
	
	/**
	 * Used to specify LESS THAN EQUAL (<=) condition.
	 * @param value Value for which LESS THAN EQUAL (<=) condition will be specified.
	 * @return ISum Interface.
	 */
	public ISum lessThanEqual(String value);
	
	/**
	 * Used to specify BETWEEN condition.
	 * @param start Start Range.
	 * @param end End Range.
	 * @return ISum Interface.
	 */
	public ISum between(String start, String end);
	
	/**
	 * Used to specify LIKE condition.
	 * @param like LIKE condition.
	 * @return ISum Interface.
	 */
	public ISum like(String like);
	
	/**
	 * Used to specify IN condition.
	 * @param values Values for IN condition.
	 * @return ISum Interface.
	 */
	public ISum in(String...values);

}
```

***

### Example: 

```java
	int sum = 0;
	
	try {
		sum = new Liquor().sum()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();

	} catch(DatabaseException de) {
		//Log it.
	}	
```