<b>IQueryBuilder Interface</b>: Exposes API's to build database queries.

```java

public interface IQueryBuilder {

	public String formCreateTableQuery(final String tableName, final Iterator<String> columnNames, final Iterator<String> columnTypes, final Iterator<String> defaultValues, final Iterator<String> checks, final Iterator<String> primaryKeys, final Iterator<Boolean> isNotNull, final Iterator<String> uniqueColumns, final String foreignKeys);

	public String formCreateIndexQuery(final String indexName, final String tableName, final Iterator<String> columnNames, final boolean isUnique);
	
	public String formDropTableQuery(final String tableName);
	
	public String formDropIndexQuery(String tableName, String indexName);
	
	public String formFetchQuery(final String tableName, final String whereClause, final Iterator<String> columnNames, final Iterator<String> groupBys, final String having, final Iterator<String> orderBy, final String limit);
	
	public String formSaveBindQuery(final String tableName, final Iterator<String> columnNames);
	
	public String formUpdateBindQuery(final String tableName, final Iterator<String> columnNames, final String whereClause);
	
	public String formDeleteQuery(final String tableName, final String whereClause);
	
	public String formCountQuery(final String tableName, final String whereClause);
	
	public String formAvgQuery(final String tableName, final String columnName);
	
	public String formMaxQuery(final String tableName, final String columnName, final String groupBy);
	
	public String formMinQuery(final String tableName, final String columnName, final String groupBy);
	
	public String formGroupConcatQuery(final String tableName, final String columnName, final String delimiter, final String whereClause);
	
	public String formSumQuery(final String tableName, final String columnName);
	
	public String formTotalQuery(final String tableName, final String columnName);
	
	public Iterator<String> formTriggers(final DatabaseMappingDescriptor databaseMappingDescriptor);
	
	public String formForeignKeys(final DatabaseMappingDescriptor databaseMappingDescriptor);
	
}

```


## 1. Generates Query To Create Table - formCreateTableQuery()
Build query to create table.

##2. Generates Query To Create Index - formCreateIndexQuery()
Build query to create index on table.

##3. Generates Query To Drop Table - formDropTableQuery()
Build query to drop table from database.

##4. Generates Query To Drop Index - formDropIndexQuery()
Build query to drop index from table.

##5. Generates Query To Fetch Tuples - formFetchQuery()
Build query to fetch data from table.

##6. Generates Query To Save Tuple - formSaveBindQuery()
Build query to save data in table.

##7. Generates Bind Query To Update Tuple - formUpdateBindQuery()
Build query to update data in table.

##8. Generates Query To Delete Tuples - formDeleteQuery()
Build query to delete data from table.

##9. Generates Query To Get Count Of Tuples - formCountQuery()
Build query to get count of tuples.

##10. Generates Query To Get Average Of Tuples - formAvgQuery()
Build query to get average of tuples. 

##11. Generates Query To Get Maximum Value Of Tuples - formMaxQuery()
Build query to get maximum of tuples.

##12. Generates Query To Get Minimum Value Of Tuples - formMinQuery()
Build query to get minimum of tuples.

##13. Generates Query To Get Group Concat Of Tuples - formGroupConcatQuery()
Build query to get group concat of tuples.

##14. Generates Query To Get Sum Of Tuples - formSumQuery()
Build query to get sum of tuples.

##15. Generates Query To Get Total Of Tuples - formTotalQuery()
Build query to get total of tuples.

##16. Generates Query To Create Trigger - formTriggers()
Build query to generate trigger.

##17. Generates Query To Create Foreign Keys - formForeignKeys()
Build query to generate foreign keys of table.