Exposes API's to get group concat that returns a string which is the concatenation of all non-NULL values of X. If parameter Y is present then it is used as the separator between instances of X. A comma (",") is used as the separator if Y is omitted. The order of the concatenated elements is arbitrary.


```java
	public IGroupConcat groupConcat() throws DatabaseException;
```

## IGroupConcat

```java
public interface IGroupConcat {

	/**
	 * Used to specify separator if Y is omitted.
	 * @param delimiter Delimiter.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat delimiter(String delimiter);
	
	/**
	 * Column name of which condition will be specified.
	 * @param column Name of column.
	 * @return IGroupConcatClause Interface.
	 */
	public IGroupConcatClause where(String column);
	
	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param whereClause Manually created where clause.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat whereClause(String whereClause);
	
	/**
	 * Used to specify AND condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return IGroupConcatClause Interface.
	 */
	public IGroupConcatClause and(String column);
	
	/**
	 * Used to specify OR condition between where clause.
	 * @param column Name of column on which condition need to be specified.
	 * @return IGroupConcatClause Interface.
	 */
	public IGroupConcatClause or(String column);

	/**
	 * Used to specify GROUP BY statement in conjunction with the aggregate functions to group the result-set by one or more columns.
	 * @param columns Name of columns.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat groupBy(String...columns);
	
	/**
	 * Used to specify HAVING clause to SQL because the WHERE keyword could not be used with aggregate functions.
	 * @param column Name of column on which condition need to be applied.
	 * @return IGroupConcatClause Interface.
	 */
	public IGroupConcatClause having(String column);

	/**
	 * Used to provide manually created Where clause, instead of using API's.
	 * @param havingClause Where clause.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat havingClause(String havingClause);
	
	/**
	 * Used to provide name of column for which average will be calculated.
	 * @param column Name of column.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat column(String column);
	
	/**
	 * Used to get average, this method should be called in last to calculate group concat.
	 * @return Return group concat.
	 * @throws DatabaseException Throws exception if any error occur while calculating group concat. 
	 */
	public Object execute() throws DatabaseException;

}
```

## IGroupConcatClause

```java
public interface IGroupConcatClause {

	/**
	 * Used to specify EQUAL TO (=) condition.
	 * @param value Value for which EQUAL TO (=) condition will be applied.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat equalTo(String value);

	/**
	 * Used to specify NOT EQUAL TO (!=) condition.
	 * @param value Value for which NOT EQUAL TO (=) condition will be applied.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat notEqualTo(String value);
	
	/**
	 * Used to specify GREATER THAN (>) condition.
	 * @param value Value for while GREATER THAN (>) condition will be specified.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat greaterThan(String value);
	
	/**
	 * Used to specify GREATER THAN EQUAL (>=) condition.
	 * @param value Value for which GREATER THAN EQUAL (>=) condition will be specified.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat greaterThanEqual(String value);
	
	/**
	 * Used to specify LESS THAN (<) condition.
	 * @param value Value for which LESS THAN (<) condition will be specified.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat lessThan(String value);
	
	/**
	 * Used to specify LESS THAN EQUAL (<=) condition.
	 * @param value Value for which LESS THAN EQUAL (<=) condition will be specified.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat lessThanEqual(String value);
	
	/**
	 * Used to specify BETWEEN condition.
	 * @param start Start Range.
	 * @param end End Range.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat between(String start, String end);
	
	/**
	 * Used to specify LIKE condition.
	 * @param like LIKE condition.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat like(String like);
	
	/**
	 * Used to specify IN condition.
	 * @param values Values for IN condition.
	 * @return IGroupConcat Interface.
	 */
	public IGroupConcat in(String...values);

}
```

***
### Example: 

```java
	int groupConcat = 0;
	
	try {
		groupConcat = new Liquor().groupConcat()
						.column(Liquor.COLUMN_NAME_WHICH_CONTAIN_NUMBRIC_VALUE)
						.where(Liquor.LIQUOR_TYPE).equalTo("RUM")
						.execute();
						
	} catch(DatabaseException de) {
		//Log it.
	}

```