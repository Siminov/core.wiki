<b>IQueryBuilder Interface</b>: Exposes API's to build database queries.

```java

public interface IQueryBuilder {

	public String formTableInfoQuery(final Map<String, Object> parameters);

	public String formFetchDatabaseVersionQuery(final Map<String, Object> parameters);
	
	public String formUpdateDatabaseVersionQuery(final Map<String, Object> parameters);
	
	public String formAlterAddColumnQuery(final Map<String, Object> parameters);

	public String formTableNames(final Map<String, Object> parameters);
	
	public String formCreateTableQuery(final Map<String, Object> parameters);

	public String formCreateIndexQuery(final Map<String, Object> parameters);
	
	public String formDropTableQuery(final Map<String, Object> parameters);
	
	public String formDropIndexQuery(final Map<String, Object> parameters);
	
	public String formSelectQuery(final Map<String, Object> parameters);

	public String formSaveBindQuery(final Map<String, Object> parameters);
	
	public String formUpdateBindQuery(final Map<String, Object> parameters);
	
	public String formDeleteQuery(final Map<String, Object> parameters);
	
	public String formCountQuery(final Map<String, Object> parameters);
	
	public String formAvgQuery(final Map<String, Object> parameters);
	
	public String formSumQuery(final Map<String, Object> parameters);
	
	public String formTotalQuery(final Map<String, Object> parameters);

	public String formMaxQuery(final Map<String, Object> parameters);
	
	public String formMinQuery(final Map<String, Object> parameters);
	
	public String formGroupConcatQuery(final Map<String, Object> parameters);
	
	public String formForeignKeyQuery(final Map<String, Object> parameters);
}
```