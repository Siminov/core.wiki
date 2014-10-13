<b>IDatabaseEvents</b> is a event handler which automatically gets triggered when action happen with database. Application have to provide implementation for <i>IDatabaseEvents</i> event notifier and register them with siminov.

```java
public interface IDatabaseEvents {

	public void onDatabaseCreated(final DatabaseDescriptor databaseDescriptor);
	
	public void onDatabaseDropped(final DatabaseDescriptor databaseDescriptor);
	
	public void onTableCreated(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMapping);
	
	public void onTableDropped(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMapping);
	
	public void onIndexCreated(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMapping, Index index);
	
	public void onIndexDropped(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMapping, Index index);
	
}

```

###### 1. On Database Created - onDatabaseCreated(DatabaseDescriptor)
It is triggered when database is created based on schema defined in DatabaseDescriptor.si.xml file. This API provides DatabaseDescriptor object for which database is created.

###### 2. On Database Dropped - onDatabaseDropped(DatabaseDescriptor)
It is triggered when database is dropped. This API provides DatabaseDescriptor object for which database is dropped.

###### 3. On Table Created - onTableCreated(DatabaseDescriptor, DatabaseMappingDescriptor)
It is triggered when a table is created in database. This API provides Database descriptor object and Database mapping descriptor object which describes table structure.

###### 4. On Table Dropped - onTableDropped(DatabaseDescriptor, DatabaseMappingDescriptor)
It is triggered when a table is deleted from database. This API provides Database descriptor object and Database mapping descriptor object for which table is dropped.

###### 5. On Index Created - onIndexCreated(DatabaseDescriptor, DatabaseMappingDescriptor, Index)
It is triggered when a index is created on table. This API provides DatabaseMappingDescriptor and Index object which defines table and index structure.

###### 6. On Index Dropped - onIndexDropped(DatabaseDescriptor, DatabaseMappingDescriptor, Index)
It is triggered when a index is dropped from table. This API provides Database descriptor object, Database mapping descriptor object and Index object which defines table and index for which index is dropped.

## Example: Siminov Template Application - IDatabase Event Handler

![Example: Siminov Template Application - IDatabase Event Handler] (https://raw.github.com/Siminov/android-orm/doc-resources/github-wiki-resources/idatabase_application_template_example.png "Example: Siminov Template Application - IDatabase Event Handler")