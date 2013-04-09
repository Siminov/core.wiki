Exposes API's to get average value of all non-NULL X within a group. String and BLOB values that do not look like numbers are interpreted as 0. The result of avg() is always a floating point value as long as at there is at least one non-NULL input even if all inputs are integers. The result of avg() is NULL if and only if there are no non-NULL inputs.


```java
	public IAverage avg() throws DatabaseException;
```

## IAverage

```java
public interface IAverage {

	/**
	 * Column name of which condition will be specified.
	 * @param column Name of column.
	 * @return IAerageClause Interface.
	 */
	public IAverageClause where(String column);
	
	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param whereClause Manually created where clause.
	 * @return IAverage Interface.
	 */
	public IAverage whereClause(String whereClause);
	
	/**
	 * Used to specify AND condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return IAerageClause Interface.
	 */
	public IAverageClause and(String column);
	
	/**
	 * Used to specify OR condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return IAverageClause Interface.
	 */
	public IAverageClause or(String column);

	/**
	 * Used to specify GROUP BY statement in conjunction with the aggregate functions to group the result-set by one or more columns.
	 * @param columns Name of columns.
	 * @return IAverage Interface.
	 */
	public IAverage groupBy(String...columns);

	/**
	 * Used to specify HAVING clause to SQL because the WHERE keyword could not be used with aggregate functions.
	 * @param column Name of column on which condition need to be applied.
	 * @return IAverageClause Interface.
	 */
	public IAverageClause having(String column);

	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param havingClause Where clause.
	 * @return IAverage Interface.
	 */
	public IAverage havingClause(String havingClause);
	
	/**
	 * Used to provide name of column for which average will be calculated.
	 * @param column Name of column.
	 * @return IAverage Interface.
	 */
	public IAverage column(String column);
	
	/**
	 * Used to get average, this method should be called in last to calculate average.
	 * @return Return average.
	 * @throws DatabaseException Throws exception if any error occur while calculating average. 
	 */
	public Object execute() throws DatabaseException;

}
```

## IAverageClause

```java
public interface IAverageClause {

	/**
	 * Used to specify EQUAL TO (=) condition.
	 * @param value Value for which EQUAL TO (=) condition will be applied.
	 * @return IAverage Interface.
	 */
	public IAverage equalTo(String value);

	/**
	 * Used to specify NOT EQUAL TO (!=) condition.
	 * @param value Value for which NOT EQUAL TO (=) condition will be applied.
	 * @return IAverage Interface.
	 */
	public IAverage notEqualTo(String value);
	
	/**
	 * Used to specify GREATER THAN (>) condition.
	 * @param value Value for while GREATER THAN (>) condition will be specified.
	 * @return IAverage Interface.
	 */
	public IAverage greaterThan(String value);
	
	/**
	 * Used to specify GREATER THAN EQUAL (>=) condition.
	 * @param value Value for which GREATER THAN EQUAL (>=) condition will be specified.
	 * @return IAverage Interface.
	 */
	public IAverage greaterThanEqual(String value);
	
	/**
	 * Used to specify LESS THAN (<) condition.
	 * @param value Value for which LESS THAN (<) condition will be specified.
	 * @return IAverage Interface.
	 */
	public IAverage lessThan(String value);
	
	/**
	 * Used to specify LESS THAN EQUAL (<=) condition.
	 * @param value Value for which LESS THAN EQUAL (<=) condition will be specified.
	 * @return IAverage Interface.
	 */
	public IAverage lessThanEqual(String value);
	
	/**
	 * Used to specify BETWEEN condition.
	 * @param start Start Range.
	 * @param end End Range.
	 * @return IAverage Interface.
	 */
	public IAverage between(String start, String end);
	
	/**
	 * Used to specify LIKE condition.
	 * @param like LIKE condition.
	 * @return IAverage Interface.
	 */
	public IAverage like(String like);
	
	/**
	 * Used to specify IN condition.
	 * @param values Values for IN condition.
	 * @return IAverage Interface.
	 */
	public IAverage in(String...values);

}

```

***

### Example: 

```java
	int average = 0;
	
	try {
		average = new Liquor().avg()
					.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
					.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
					.execute();

	} catch(DatabaseException de) {
		//Log it.
	}
	
```