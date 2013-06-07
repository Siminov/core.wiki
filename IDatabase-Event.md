<b>IDatabase</b> is a event handler which automatically gets triggered when action happen with database. Application have to provide implementation for <i>IDatabase</i> event notifier and register them with siminov.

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

###### 1. Database Created - databaseCreated(DatabaseDescriptor)
It is triggered when database is created based on schema defined in DatabaseDescriptor.si.xml file. This API provides DatabaseDescriptor object for which database is created.

###### 2. Database Dropped - databaseDropped(DatabaseDescriptor)
It is triggered when database is dropped. This API provides DatabaseDescriptor object for which database is dropped.

###### 3. Table Created - tableCreated(DatabaseDescriptor, DatabaseMappingDescriptor)
It is triggered when a table is created in database. This API provides Database descriptor object and Database mapping descriptor object which describes table structure.

###### 4. Table Dropped - tableDropped(DatabaseDescriptor, DatabaseMappingDescriptor)
It is triggered when a table is deleted from database. This API provides Database descriptor object and Database mapping descriptor object for which table is dropped.

###### 5. Index Created - indexCreated(DatabaseDescriptor, DatabaseMappingDescriptor, Index)
It is triggered when a index is created on table. This API provides DatabaseMappingDescriptor and Index object which defines table and index structure.

###### 6. Index Dropped - indexDropped(DatabaseDescriptor, DatabaseMappingDescriptor, Index)
It is triggered when a index is dropped from table. This API provides Database descriptor object, Database mapping descriptor object and Index object which defines table and index for which index is dropped.

## Example: Siminov Template Application - IDatabase Event Handler

![Example: Siminov Template Application - IDatabase Event Handler] (https://raw.github.com/Siminov/android-orm/doc-resources/github-wiki-resources/idatabase_application_template_example.png "Example: Siminov Template Application - IDatabase Event Handler")