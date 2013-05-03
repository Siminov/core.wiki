Database class provides following API's to delete tuples from table.

```java
	public IDelete void delete() throws DatabaseException { }
```

## IDelete

```java

public interface IDelete {

	public IDeleteClause where(String column);
	
	public IDelete whereClause(String whereClause); 

	public IDeleteClause and(String column);
	
	public IDeleteClause or(String column);

	public Object execute() throws DatabaseException;

}
```

## IDeleteClause

```java

public interface IDeleteClause {

	public String INTERFACE_NAME = IDeleteClause.class.getName();

	public IDelete equalTo(String value);

	public IDelete notEqualTo(String value);
	
	public IDelete greaterThan(String value);
	
	public IDelete greaterThanEqual(String value);
	
	public IDelete lessThan(String value);
	
	public IDelete lessThanEqual(String value);
	
	public IDelete between(String start, String end);
	
	public IDelete like(String like);
	
	public IDelete in(String...values);

}

```

