<b>IDatabse Interface</b>: Exposes methods to deal with actual database object. It has methods to open, create, close, and execute query's.

> <b>Note</b>
> - Application developer can provide their own implementation for this interface.

```java
public interface IDatabase {

	public void openOrCreate(final DatabaseDescriptor databaseDescriptor) throws DatabaseException;

	public void close(final DatabaseDescriptor databaseDescriptor) throws DatabaseException;

	public void executeQuery(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMappingDescriptor, final String query) throws DatabaseException;

	public void executeBindQuery(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMappingDescriptor, final String query, final Iterator<Object> columnValues) throws DatabaseException;

	public Iterator<Map<String, Object>> executeFetchQuery(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMappingDescriptor, final String query) throws DatabaseException;

	public void executeMethod(final String methodName, final Object parameters) throws DatabaseException;

}
```

## 1. Open Or Create - openOrCreate(Path):