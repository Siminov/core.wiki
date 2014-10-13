It holds meta data about application needed by Siminov.

## 1. siminov.orm.resource.ResourceManager

```java
/**
 It handles and provides all resources needed by SIMINOV.
 Such As: Provides Application Descriptor, Database Descriptor, Library Descriptor,                                        Database Mapping.
 */
public final class ResourceManager {

	/**
	 * It provides an singleton instance of ResourceManager class.
	 * 
	 * @return Resources instance.
	 */
	public static ResourceManager getInstance();

	/**
	 * Returns Application Context provided by application.
	 * 
	 * @return Application Context (android.content.Context).
	 */
	public Context getApplicationContext();
	
	/**
	 * Set Application context provided by application.
	 * @param context Application Context (android.content.Context).
	 */
	public void setApplicationContext(final Context context);
	
	/**
	 * Get Application Descriptor object of application.
	 * @return Application Descriptor.
	 */
	public ApplicationDescriptor getApplicationDescriptor();
	
	/**
	 * Set Application Descriptor of application.
	 * @param applicationDescriptor Application Descriptor object.
	 */
	public void setApplicationDescriptor(final ApplicationDescriptor applicationDescriptor);
	
	/**
	 * Get iterator of all database descriptors provided in Application Descriptor file.
		<p>
			<pre>
Example: ApplicationDescriptor.si.xml
	
	{@code
	<siminov>
	
		<database-descriptors>
			<database-descriptor>DatabaseDescriptor.si.xml</database-descriptor>
		</database-descriptors>

	</siminov>
	}
	
			</pre>
		</p>
	 * @return Iterator which contains all database descriptor paths provided.
	 */
	public Iterator<String> getDatabaseDescriptorPaths();

	/**
	 * Get DatabaseDescriptor based on path provided as per defined in Application Descriptor file.
		<p>
			<pre>
			
Example: ApplicationDescriptor.si.xml
	
	{@code
	<siminov>
	
		<database-descriptors>
			<database-descriptor>DatabaseDescriptor.si.xml</database-descriptor>
		</database-descriptors>

	</siminov>
	}
	
			</pre>
		</p>
	 
	 * @param databaseDescriptorPath Iterator which contains all database descriptor paths provided.
	 * @return Database Descriptor
	 */
	public DatabaseDescriptor getDatabaseDescriptorBasedOnPath(final String databaseDescriptorPath);
	
	/**
	 * Get Database Descriptor based on database descriptor name provided as per defined in Database Descriptor file.
		<p>
			<pre>
			
Example: DatabaseDescriptor.xml
	
	{@code
	<database-descriptor>
	
		<property name="database_name">SIMINOV-TEMPLATE</property>
		
	</database-descriptor>
	}
	
			</pre>
		</p>
	 
	 * 
	 * @param databaseDescriptorName Database Descriptor object based on database descriptor name provided.
	 * @return
	 */
	public DatabaseDescriptor getDatabaseDescriptorBasedOnName(final String databaseDescriptorName);
	
	/**
	 * Get all Database Descriptors object.
	 * @return Iterator which contains all Database Descriptors.
	 */
	public Iterator<DatabaseDescriptor> getDatabaseDescriptors();
	
	/**
	 * Get Database Descriptor based on POJO class name provided.
	 * 
	 * @param className POJO class name.
	 * @return Database Descriptor object in respect to POJO class name.
	 */
	public DatabaseDescriptor getDatabaseDescriptorBasedOnClassName(final String className);

	/**
	 * Get database descriptor name based on class name
	 * @param className Name of Class
	 * @return Database Descriptor Name
	 */
	public String getDatabaseDescriptorNameBasedOnClassName(final String className);
	
	/**
	 * Get Database Descriptor based on table name provided.
	 * 
	 * @param tableName Name of table.
	 * @return Database Descriptor object in respect to table name.
	 */
	public DatabaseDescriptor getDatabaseDescriptorBasedOnTableName(final String tableName);
		
	/**
	 * Get database descriptor name based on table name
	 * @param tableName Name of Table
	 * @return Database Descriptor Name
	 */
	public String getDatabaseDescriptorNameBasedOnTableName(final String tableName);
	
	/**
	 * Get Database Mapping based on POJO class name provided.
	 * 
	 * @param className POJO class name.
	 * @return Database Mapping object in respect to POJO class name.
	 */
	public DatabaseMappingDescriptor getDatabaseMappingDescriptorBasedOnClassName(final String className);
	
	/**
	 * Get Database Mapping based on table name provided.
	 * 
	 * @param tableName Name of table.
	 * @return Database Descriptor object in respect to table name.
	 */
	public DatabaseMappingDescriptor getDatabaseMappingDescriptorBasedOnTableName(final String tableName);
	
	/**
	 * Get all database mapping descriptors
	 * @return Database Mapping Descriptors
	 */
	public Iterator<DatabaseMappingDescriptor> getDatabaseMappingDescriptors();
	
	/**
	 * Get database mapping descriptor Object based on class name provided. If database mapping descriptor object not present in resource layer, it will parse DatabaseMappingDescriptor.si.xml file defined by application and will place it in resource layer.
	 * @param className Full name of class.
	 * @return DatabaseMappingDescriptor object.
	 * @throws SiminovException If any exception occur while getting database mapping descriptor object.
	 */
	public DatabaseMappingDescriptor requiredDatabaseMappingDescriptorBasedOnClassName(final String className);
	
	/**
	 * Get IDatabase object based on Database Descriptor name.
	 * @param databaseName Name of Database Descriptor.
	 * @return IDatabase object.
	 */
	public DatabaseBundle getDatabaseBundle(final String databaseName);
	
	/**
	 * Get all IDatabase objects contain by application.
	 * @return Iterator which contains all IDatabase objects.
	 */
	public Iterator<DatabaseBundle> getDatabaseBundles();
	
	/**
	 * Remove IDatabase object from Resources based on Database Descriptor name.
	 * @param databaseDescriptorName Database Descriptor name.
	 */
	public void removeDatabaseBundle(final String databaseDescriptorName);	

	/**
	 * Get SIMINOV-EVENT Handler
	 * @return ISiminovEvents implementation object as per defined by application.
	 */
	public ISiminovEvents getSiminovEventHandler();
	
	/**
	 * Get DATABASE-EVENT Handler
	 * @return IDatabaseEvents implementation object as per defined by application.
	 */
	public IDatabaseEvents getDatabaseEventHandler();
}

```

> <b>Note</b>
> - Only GET API's shown, for rest visit Javadoc.