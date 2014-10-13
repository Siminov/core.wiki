It holds Model POJO classes and Annotation defination required for database mapping descriptor.

## 1. siminov.orm.model.ApplicationDescriptor

```java

/**
 * Exposes methods to GET and SET Application Descriptor information as per define in ApplicationDescriptor.si.xml file by application.
	<p>
		<pre>
		
Example:
	{@code
		
	<siminov>
	    
		<!-- General Application Description Properties -->
		
			<!-- Mandatory Field -->
		<property name="name">application_name</property>	
		
			<!-- Optional Field -->
		<property name="description">application_description</property>
		
			<!-- Mandatory Field (Default is 0.0) -->
		<property name="version">application_version</property>
	
	
		<!-- Database Descriptors Used By Application (zero-to-many) -->	
			<!-- Optional Field's -->
		<database-descriptors>
			<database-descriptor>full_path_of_database_descriptor_file</database-descriptor>
		</database-descriptors>
			
	
		<!-- Library Descriptors Used By Application (zero-to-many) -->
			<!-- Optional Field's -->
		<library-descriptors>
		 	<library-descriptor>full_path_of_library_descriptor_file</library-descriptor>   
		</library-descriptors>
		
			
		<!-- Event Handlers Implemented By Application (zero-to-many) -->
		
			<!-- Optional Field's -->
		<event-handlers>
			<event-handler>full_class_path_of_event_handler_(ISiminovHandler/IDatabaseHandler)</event-handler>
		</event-handlers>
	
	</siminov>

	}
	
		</pre>
	</p>
 *
 */
public class ApplicationDescriptor implements IDescriptor {

	/**
	 * Get Application Descriptor Name as per defined in ApplicationDescriptor.si.xml file.
	 * @return Application Descriptor Name.
	 */
	public String getName();
	

	/**
	 * Set Application Descriptor Name as per defined in ApplicationDescriptor.si.xml file.
	 * @param name Name of Application Descriptor.
	 */
	public void setName(final String name);
	
	
	/**
	 * Set Description of Application as per defined in ApplicationDescriptor.si.xml file.
	 * @return Description of application.
	 */
	public String getDescription();
	
	
	/**
	 * Set Description of Application as per defined in ApplicationDescriptor.si.xml file.
	 * @param description Description of application.
	 */
	public void setDescription(final String description);
	
	
	/**
	 * Get Version of Application as per defined in ApplicationDescriptor.si.xml file.
	 * @return Version of application.
	 */
	public double getVersion();
	
	
	/**
	 * Set Version of Application as per defined in ApplicationDescriptor.si.xml file.
	 * @param version Version of application.
	 */
	public void setVersion(final double version);
	

	/**
	 * Get all Properties defined in descriptor.
	 * @return All Property Values.
	 */
	public Iterator<String> getProperties();
	
	
	/**
	 * Get Property based on name provided.
	 * @param name Name of Property.
	 * @return Property value.
	 */
	public String getProperty(String name);
	

	/**
	 * Check whether Property exist or not.
	 * @param name Name of Property.
	 * @return true/false, TRUE if property exist, FALSE if property does not exist.
	 */
	public boolean containProperty(String name);
	
	
	/**
	 * Add Property in property pool.
	 * @param name Name of Property.
	 * @param value value of Property.
	 */
	public void addProperty(String name, String value);
	
	
	/**
	 * Remove Property from property pool.
	 * @param name Name of Property.
	 */
	public void removeProperty(String name);
	

	/**
	 * Check whether database needed by application or not.
	 * @return TRUE: If database needed by application, FALSE: If database is not needed by application.
	 */
	public boolean isDatabaseNeeded();
	
	
	/**
	 * Check whether database descriptor exists in Resources or not.
	 * @param databaseDescriptor Database Descriptor object.
	 * @return TRUE: If Database Descriptor exists in Resources, FALSE: If Database Descriptor does not exists in Resources.
	 */
	public boolean containsDatabaseDescriptor(final DatabaseDescriptor databaseDescriptor);
	

	/**
	 * Check whether database descriptor exists in Resources or not, based on database descriptor path.
	 * @param containDatabaseDescriptorPath Database Descriptor path.
	 * @return TRUE: If Database Descriptor exists in Resources, FALSE: If Database Descriptor does not exists in Resources.
	 */
	public boolean containsDatabaseDescriptorBasedOnPath(final String containDatabaseDescriptorPath);
	

	/**
	 * Check whether database descriptor exists in Resources or not, based on Database Descriptor name.
	 * @param databaseDescriptorName Database Descriptor Name.
	 * @return TRUE: If Database Descriptor exists in Resources, FALSE: If Database Descriptor does not exists in Resources.
	 */
	public boolean containsDatabaseDescriptorBasedOnName(final String databaseDescriptorName);
	
	
	/**
	 * Get Database Descriptor based on Database Descriptor Name.
	 * @param databaseDescriptorName Database Desciptor Name.
	 * @return Database Descriptor Object.
	 */
	public DatabaseDescriptor getDatabaseDescriptorBasedOnName(final String databaseDescriptorName);
	

	/**
	 * Get Database Descriptor based on Database Descriptor Path.
	 * @param databaseDescriptorPath Database Descriptor Path.
	 * @return Database Descriptor Object.
	 */
	public DatabaseDescriptor getDatabaseDescriptorBasedOnPath(final String databaseDescriptorPath);
	
	
	/**
	 * Get all database descriptor paths as per contained in ApplicationDescriptor.si.xml file.
	 * @return Iterator which contains all database descriptor paths.
	 */
	public Iterator<String> getDatabaseDescriptorPaths();
	
	
	/**
	 * Get all database descriptor names as per needed by application.
	 * @return Iterator which contains all database descriptor names.
	 */
	public Iterator<String> getDatabaseDescriptorNames();
	
	
	/**
	 * Add Database Descriptor path as per contained in ApplicationDescriptor.si.xml file.
	 * @param databaseDescriptorPath DatabaseDescriptor path.
	 */
	public void addDatabaseDescriptorPath(final String databaseDescriptorPath);
	
	
	/**
	 * Get all database descriptor objects contains by Siminov.
	 * @return Iterator which contains all database descriptor objects.
	 */
	public Iterator<DatabaseDescriptor> getDatabaseDescriptors();
	
	
	/**
	 * Add Database Descriptor object in respect to database descriptor path.
	 * @param databaseDescriptorPath Database Descriptor Path.
	 * @param databaseDescriptor Database Descriptor Object.
	 */
	public void addDatabaseDescriptor(final String databaseDescriptorPath, final DatabaseDescriptor databaseDescriptor);
	

	/**
	 * Remove Database Descriptor from Resources based on database path provided, as per defined in ApplicationDescriptor.si.xml file
	 * @param databaseDescriptorPath Database Descriptor Path.
	 */
	public void removeDatabaseDescriptorBasedOnPath(final String databaseDescriptorPath);
	
	
	/**
	 * Remove Database Descriptor from Resources based in database name provided, as per defined in DatabaseDescriptor.si.xml file
	 * @param databaseDescriptorName DatabaseDescriptor Name.
	 */
	public void removeDatabaseDescriptorBasedOnName(final String databaseDescriptorName);
	
	
	/**
	 * Remove DatabaseDescriptor object from Resources.
	 * @param databaseDescriptor DatabaseDescriptor object which needs to be removed.
	 */
	public void removeDatabaseDescriptor(final DatabaseDescriptor databaseDescriptor);
	
	
	/**
	 * Add library descriptor path
	 * @param libraryDescriptorPath Library Descriptor Path 
	 */
	public void addLibraryDescriptorPath(final String libraryDescriptorPath);
	
	
	/**
	 * Get all library descriptor paths
	 * @return Library Descriptor Paths
	 */
	public Iterator<String> getLibraryDescriptorPaths();
	
	
	/**
	 * Check whether it contains library descriptor path or not
	 * @param libraryDescriptorPath Path of Library Descriptor
	 * @return (true/false) TRUE: If library descriptor path exists | FALSE: If library descriptor path does not exists.
	 */
	public boolean containLibraryDescriptorPath(final String libraryDescriptorPath);
	
	
	/**
	 * Remove library descriptor path
	 * @param libraryDescriptorPath Path of library descriptor 
	 */
	public void removeLibraryDescriptorPath(final String libraryDescriptorPath);
	
	
	/**
	 * Get all event handlers as per defined in ApplicationDescriptor.si.xml file.
	 * @return All event handlers defined in ApplicationDescriptor.si.xml file
	 */
	public  Iterator<String> getEvents();
	
	
	/**
	 * Add event as per defined in ApplicationDescriptor.si.xml file.
	 * @param event Event Handler class name.
	 */
	public void addEvent(final String event);
	
		
	/**
	 * Remove event as per defined event name
	 * @param event Name of the event
	 */
	public void removeEvent(final String event);
}

```

## 2. siminov.orm.model.DatabaseDescriptor

```java

/**
 * Exposes methods to GET and SET Database Descriptor information as per define in DatabaseDescriptor.si.xml file by application.
	<p>
		<pre>
		
Example:
	{@code
	
	<database-descriptor>
	
	    <!-- General Database Descriptor Properties -->
	    
		    <!-- Mandatory Field -->
		<property name="database_name">name_of_database_file</property>
	
			<!-- Optional Field (Default is sqlite)-->
		<property name="type">type_of_database</property>
	
			<!-- Mandatory Field -->
		<property name="version">database_version</property>
				
			<!-- Optional Field -->
		<property name="description">database_description</property>
	
			<!-- Optional Field (Default is false) -->
		<property name="transaction_safe">true/false</property>
		
			<!-- Optional Field (Default is false) -->
		<property name="external_storage">true/false</property>
			
	
	
		<!-- Database Mapping Descriptor Paths Needed Under This Database Descriptor -->
		
			<!-- Optional Field -->
		<database-mapping-descriptors>
			<database-mapping-descriptor>full_path_of_database_mapping_descriptor_file</database-mapping-descriptor>
		</database-mapping-descriptors>
		
	</database-descriptor>

	}
	
		</pre>
	</p>
*/
public class DatabaseDescriptor implements IDescriptor {
	
	/**
	 * Get database descriptor name as defined in DatabaseDescriptor.si.xml file.
	 * @return Database Descriptor Name.
	 */
	public String getDatabaseName();
	
	
	/**
	 * Set database descriptor name as per defined in DatabaseDescriptor.si.xml file.
	 * @param databaseName Database Descriptor Name.
	 */
	public void setDatabaseName(final String databaseName);
	
	
	/**
	 * Get type of database
	 * @return Type of database
	 */
	public String getType();
	
	
	/**
	 * Set type of database
	 * @param type Type of database
	 */
	public void setType(String type);
	

	/**
	 * Get version of database 
	 * @return Version of database
	 */
	public double getVersion();
	
	
	/**
	 * Set Version of Application as per defined in ApplicationDescriptor.si.xml file.
	 * @param version Version of application.
	 */
	public void setVersion(final long version);
	
	
	/**
	 * Get description as per defined in DatabaseDescriptor.si.xml file.
	 * @return Description defined in DatabaseDescriptor.si.xml file.
	 */
	public String getDescription();
	
	
	/**
	 * Set description as per defined in DatabaseDescritor.xml file.
	 * @param description Description defined in DatabaseDescriptor.si.xml file.
	 */
	public void setDescription(final String description);
	
	
	/**
	 * Check whether database needs to be stored on SDCard or not.
	 * @return TRUE: If external_storage defined as true in DatabaseDescriptor.si.xml file, FALSE: If external_storage defined as false in DatabaseDescritor.xml file.
	 */
	public boolean isExternalStorageEnable();
	
	
	/**
	 * Set the external storage value as per defined in DatabaseDescriptor.si.xml file.
	 * @param isExternalStorageEnable (true/false) External Storage Enable Or Not.
	 */
	public void setExternalStorageEnable(final boolean isExternalStorageEnable);
	
	
	/**
	 * Check whether database transactions to make multi-threading safe or not.
	 * @return TRUE: If locking is required as per defined in DatabaseDescriptor.si.xml file, FALSE: If locking is not required as per defined in DatabaseDescriptor.si.xml file.
	 */
	public boolean isTransactionSafe();
	
	
	/**
	 * Set database locking as per defined in DatabaseDescriptor.si.xml file.
	 * @param transactionSafe (true/false) database locking as per defined in DatabaseDescriptor.si.xml file.
	 */
	public void setTransactionSafe(final boolean transactionSafe);
	
	
	/**
	 * Get all Properties defined in descriptor.
	 * @return All Property Values.
	 */
	public Iterator<String> getProperties();
	
	
	/**
	 * Get Property based on name provided.
	 * @param name Name of Property.
	 * @return Property value.
	 */
	public String getProperty(String name);
	

	/**
	 * Check whether Property exist or not.
	 * @param name Name of Property.
	 * @return true/false, TRUE if property exist, FALSE if property does not exist.
	 */
	public boolean containProperty(String name);
	
	
	/**
	 * Add Property in property pool.
	 * @param name Name of Property.
	 * @param value value of Property.
	 */
	public void addProperty(String name, String value);
	
	
	/**
	 * Remove Property from property pool.
	 * @param name Name of Property.
	 */
	public void removeProperty(String name);
	
	
	/**
	 * Check whether database mapping object exists or not, based on table name.
	 * @param tableName Name of table.
	 * @return TRUE: If database mapping exists, FALSE: If database mapping does not exists.
	 */
	public boolean containsDatabaseMappingDescriptorBasedOnTableName(final String tableName);
	
	
	/**
	 * Check whether database mapping object exists or not, based on POJO class name.
	 * @param className POJO class name.
	 * @return TRUE: If database mapping exists, FALSE: If database mapping does not exists.
	 */
	public boolean containsDatabaseMappingDescriptorBasedOnClassName(final String className);
	
	
	/**
	 * Get all database mapping paths as per defined in DatabaseDescriptor.si.xml file.
	 * @return Iterator which contain all database mapping paths.
	 */
	public Iterator<String> getDatabaseMappingDescriptorPaths();
	

	/**
	 * Add database mapping path as per defined in DatabaseDescriptor.si.xml file.
	 	<p>
	 		<pre>
	 		
EXAMPLE:
	{@code
	<database-descriptor>
		<database-mappings>
			<database-mapping path="Liquor-Mappings/Liquor.xml" />
			<database-mapping path="Liquor-Mappings/LiquorBrand.xml" />
		</database-mappings>
	</database-descriptor>
	}
	
		</pre>
	</p>
	 
	 * @param databaseMappingDescriptorPath Database Mapping Path.
	 */
	public void addDatabaseMappingDescriptorPath(final String databaseMappingDescriptorPath);
	

	/**
	 * Get all database mapping objects contained.
	 * @return All database mapping objects.
	 */
	public Iterator<DatabaseMappingDescriptor> getDatabaseMappingDescriptors();
	

	/**
	 * Get database mapping object based on table name.
	 * @param tableName Name of table.
	 * @return DatabaseMapping object based on table name.
	 */
	public DatabaseMappingDescriptor getDatabseMappingDescriptorBasedOnTableName(final String tableName);
	

	/**
	 * Get database mapping object based on POJO class name.
	 * @param className POJO class name.
	 * @return Database Mapping object.
	 */
	public DatabaseMappingDescriptor getDatabseMappingDescriptorBasedOnClassName(final String className);
	
	
	/**
	 * Get database mapping object based on path.
	 * @param databaseMappingDescriptorPath Database Mapping path as per defined in Database Descriptor.xml file.
	 * @return Database Mapping object.
	 */
	public DatabaseMappingDescriptor getDatabseMappingDescriptorBasedOnPath(final String databaseMappingDescriptorPath);
	
	
	/**
	 * Add database mapping object in respect to database mapping path.
	 * @param databaseMappingDescriptorPath Database Mapping Path.
	 * @param databaseMappingDescriptor Database Mapping object.
	 */
	public void addDatabaseMappingDescriptor(final String databaseMappingDescriptorPath, final DatabaseMappingDescriptor databaseMappingDescriptor);
	

	/**
	 * Remove database mapping object based on database mapping path.
	 * @param databaseMappingDescriptorPath Database Mapping Path.
	 */
	public void removeDatabaseMappingDescriptorBasedOnPath(final String databaseMappingDescriptorPath);
	
	
	/**
	 * Remove database mapping object based on POJO class name.
	 * @param className POJO class name.
	 */
	public void removeDatabaseMappingDescriptorBasedOnClassName(final String className);
	
	
	/**
	 * Remove database mapping object based on table name.
	 * @param tableName Name of table.
	 */
	public void removeDatabaseMappingDescriptorBasedOnTableName(final String tableName);
	
	
	/**
	 * Remove database mapping object based on database mapping object.
	 * @param databaseMappingDescriptor Database Mapping object which needs to be removed.
	 */
	public void removeDatabaseMappingDescriptor(final DatabaseMappingDescriptor databaseMappingDescriptor);
	
	
	/**
	 * Get all database mapping objects in sorted order. The order will be as per defined in DatabaseDescriptor.si.xml file.
	 * @return Iterator which contains all database mapping objects.
	 */
	public Iterator<DatabaseMappingDescriptor> orderedDatabaseMappingDescriptors();
	
}
```

## 3. siminov.orm.model.LibraryDescriptor

```java
/**
 * Exposes methods to GET and SET Library Descriptor information as per define in LibraryDescriptor.si.xml file by application.
	<p>
		<pre>
		
Example:
	{@code
	
	<library-descriptor>
	
	    <!-- General Properties Of Library -->
	    
	    <!-- Mandatory Field -->
		<property name="name">name_of_library</property>
		
		<!-- Optional Field -->
		<property name="description">description_of_library</property>
	
		
		
		<!-- Database Mappings Needed Under This Library Descriptor -->
		
		<!-- Optional Field -->
			<!-- Database Mapping Descriptors -->
		<database-mapping-descriptors>
			<database-mapping-descriptor>name_of_database_descriptor.full_path_of_database_mapping_descriptor_file</database-mapping-descriptor>
		</database-mapping-descriptors>
		 
	</library-descriptor>
	
	}
	
		</pre>
	</p>
 *
 */
public class LibraryDescriptor implements IDescriptor {


	/**
	 * Get library name.
	 * @return
	 */
	public String getName();
	
	
	/**
	 * Set library name as per defined in LibraryDescriptor.si.xml
	 * @param name
	 */
	public void setName(final String name);
	
	
	/**
	 * Get descriptor as per defined in LibraryDescriptor.si.xml
	 * @return
	 */
	public String getDescription();
	
	
	/**
	 * Set description as per defined in LibraryDescritor.core.xml
	 * @param description
	 */
	public void setDescription(final String description);
	

	/**
	 * Get all Properties defined in descriptor.
	 * @return All Property Values.
	 */
	public Iterator<String> getProperties();
	
	
	/**
	 * Get Property based on name provided.
	 * @param name Name of Property.
	 * @return Property value.
	 */
	public String getProperty(String name);
	

	/**
	 * Check whether Property exist or not.
	 * @param name Name of Property.
	 * @return true/false, TRUE if property exist, FALSE if property does not exist.
	 */
	public boolean containProperty(String name);
	
	
	/**
	 * Add Property in property pool.
	 * @param name Name of Property.
	 * @param value value of Property.
	 */
	public void addProperty(String name, String value);
	
	
	/**
	 * Remove Property from property pool.
	 * @param name Name of Property.
	 */
	public void removeProperty(String name);
	

	/**
	 * Check whether database mapping object exists or not, based on table name.
	 * @param tableName Name of table.
	 * @return TRUE: If database mapping exists, FALSE: If database mapping does not exists.
	 */
	public boolean containsDatabaseMappingBasedOnTableName(final String tableName);
	
	
	/**
	 * Check whether database mapping object exists or not, based on POJO class name.
	 * @param className POJO class name.
	 * @return TRUE: If database mapping exists, FALSE: If database mapping does not exists.
	 */
	public boolean containsDatabaseMappingBasedOnClassName(final String className);
	

	/**
	 * Get all database mapping paths as per defined in DatabaseDescriptor.si.xml file.
	 * @return Iterator which contain all database mapping paths.
	 */
	public Iterator<String> getDatabaseMappingPaths();
	

	/**
	 * Add database mapping path as per defined in DatabaseDescriptor.si.xml file.
	 	<p>
	 		<pre>
	 		
EXAMPLE:
	{@code
	<database-descriptor>
		<database-mappings>
			<database-mapping path="Liquor-Mappings/Liquor.xml" />
			<database-mapping path="Liquor-Mappings/LiquorBrand.xml" />
		</database-mappings>
	</database-descriptor>
	}
	
		</pre>
	</p>
	 
	 * @param databaseMappingPath Database Mapping Path.
	 */
	public void addDatabaseMappingPath(final String databaseMappingPath);
	
	
	/**
	 * Get all database mapping objects contained.
	 * @return All database mapping objects.
	 */
	public Iterator<DatabaseMappingDescriptor> getDatabseMappings();
	

	/**
	 * Get database mapping object based on table name.
	 * @param tableName Name of table.
	 * @return DatabaseMapping object based on table name.
	 */
	public DatabaseMappingDescriptor getDatabseMappingBasedOnTableName(final String tableName);
	

	/**
	 * Get database mapping object based on POJO class name.
	 * @param className POJO class name.
	 * @return Database Mapping object.
	 */
	public DatabaseMappingDescriptor getDatabseMappingBasedOnClassName(final String className);
	

	/**
	 * Get database mapping object based on path.
	 * @param databaseMappingPath Database Mapping path as per defined in Database Descriptor.xml file.
	 * @return Database Mapping object.
	 */
	public DatabaseMappingDescriptor getDatabseMappingBasedOnPath(final String libraryDatabaseMappingPath);
	
	
	/**
	 * Add database mapping object in respect to database mapping path.
	 * @param databaseMappingPath Database Mapping Path.
	 * @param databaseMapping Database Mapping object.
	 */
	public void addDatabaseMapping(final String libraryDatabaseMappingPath, final DatabaseMappingDescriptor databaseMapping);
	

	/**
	 * Remove database mapping object based on database mapping path.
	 * @param databaseMappingPath Database Mapping Path.
	 */
	public void removeDatabaseMappingBasedOnPath(final String databaseMappingPath);
	
	
	/**
	 * Remove database mappping object based on POJO class name.
	 * @param className POJO class name.
	 */
	public void removeDatabaseMappingBasedOnClassName(final String className);
	
	
	/**
	 * Remove database mapping object based on table name.
	 * @param tableName Name of table.
	 */
	public void removeDatabaseMappingBasedOnTableName(final String tableName);
	
	
	/**
	 * Remove database mapping object based on database mapping object.
	 * @param databaseMapping Database Mapping object which needs to be removed.
	 */
	public void removeDatabaseMapping(final DatabaseMappingDescriptor databaseMapping);
	
	
	/**
	 * Get all database mapping objects in sorted order. The order will be as per defined in DatabaseDescriptor.si.xml file.
	 * @return Iterator which contains all database mapping objects.
	 */
	public Iterator<DatabaseMappingDescriptor> orderedDatabaseMappings();
}

```

## 4. siminov.orm.model.DatabaseMappingDescriptor

```java
/**
Exposes methods to GET and SET Library Descriptor information as per define in   DatabaseDescriptor.si.xml or LibraryDescriptor.si.xml  file by application.
*/
public final class DatabaseMappingDescriptor {

	/**
	 Get table name.
	*/
	public String getTableName();

	/**
	 Get POJO class name.
	*/
	public String getClassName();

	/**
	 Check weather column exists based on column name.
	*/
	public boolean containsColumnBasedOnColumnName(final String columnName);

	/**
	 Check weather column exists based on variable name.
	*/
	public boolean containsColumnBasedOnVariableName(final String variableName);

	/**
	 Get column based on column name.
	*/
	public Column getColumnBasedOnColumnName(final String columnName);

	/**
	 Get column based on variable name.
	*/
	public Column getColumnBasedOnVariableName(final String variableName);

	/**
	 Get all column names.
	*/
	public Iterator<String> getColumnNames();

	/**
	 Get all columns.
	*/
	public Iterator<Column> getColumns();
 	
	/**
	 Check weather index exists based in index name.
	*/
	public boolean containsIndex(final String indexName);



	/**
	 Get index object based on index name.
	*/
	public Index getIndex(final String indexName);

	/**
	 Get all index names.
	*/
	public Iterator<String> getIndexNames();

	/**
	 Get all indexs.
	*/
	public Iterator<Index> getIndexes();

	/**
	 Check weather reference object exists or not based on map to name.
	*/
	public boolean containsReferenceBasedOnMapTo(final String mapTo);

	/**
	 Get reference object based on map to.
	*/
	public Reference getReferenceBasedOnMapTo(final String mapTo);

	/**
	 Get all reference map to names.
	*/
	public Iterator<String> getReferenceMapToNames();

	/**
	 Get all reference objects.
	*/
	public Iterator<Reference> getReferences();

	/**
	 Check weather map object exists based on map name.
	*/
	public boolean containsMapBasedOnMap(final String map);

	/**
	 Check weather map object exists based on map to name.
	*/
	public boolean containsMapBasedOnMapTo(final String mapTo);

	/**
	 Get map object based on map name.
	*/
	public Map getMapBasedOnMap(final String map);



	/**
	 Get map object based on map to name.
	*/
	public Map getMapBasedOnMapTo(final String mapTo);

	/**
	 Get all map object map names.
	*/
	public Iterator<String> getMapMapNames();

	/**
	 Get all map object map names.
	*/
	public Iterator<String> getMapMapNames();

	/**
	 Get all map object map to names.
	*/
	public Iterator<String> getMapMapToNames();

	/**
	 Get all maps.
	*/
	public Iterator<Map> getMaps();



		/**
	 	Exposes methods to GET and SET Column information as per define in DatabaseMappingDescriptor.si.xml file by application.
		*/
		public static final class Column {

			/**
		 	Get variable name.
			*/
			public String getVariableName();
	
			/**
			 Get column name.
			*/
			public String getColumnName();

			/**
			 Get type of column.
			*/
			public String getType();

			/**
			 Get POJO class column getter method name.
			*/
			public String getGetterMethodName();

			/**
			 Get POJO class column setter method name.
			*/
			public String getSetterMethodName();

			/**
		 	 Get default value of column.
			*/
			public String getDefaultValue();

			/**
			 Get check constraint of column.
			*/
			public String getCheck();

			/**
			 Check weather column is primary key.
			*/
			public boolean isPrimaryKey();

			/**
		 	 Check weather column is unique or not.
			*/
			public boolean isUnique();

			/**
		 	 Check weather column value can be not or not.
			*/
			public boolean isNotNull();

		}

		/**
	 	Exposes methods to GET and SET Reference information as per define in DatabaseMappingDescriptor.si.xml file by application.
		*/
		public static final class Reference {

			/**
			 Get action needs to be performed when delete occur.
			*/
			public String getOnDeleteAction();

			/**
		 	 Get action needs to be performed when update occur.
			*/
			public String getOnUpdateAction();

			/**
			 Get map to name.
			*/
			public String getMapTo();

			/**
			 Check weather map object exists based on refer.
			*/
			public boolean containsMapBasedOnRefer(final String refer);

			/**
		 	 Check weather map object exists based on refer to name.
			*/
			public boolean containsMapBasedOnReferTo(final String referTo);

			/**
			 Get map object based on refer name.
			*/
			public Map getMapBasedOnRefer(final String refer);

			/**
			 Get map object based on refer to name.	
			*/
			public Map getMapBasedOnReferTo(final String referTo);

			/**
			 Get all map refer names.
			*/
			public Iterator<String> getMapReferNames();

			/**
			 Get all map refer to names.
			*/
			public Iterator<String> getMapReferToNames();

			/**
			 Get all map objects.
			*/
			public Iterator<Map> getMaps();

		}

		/**
	 	 Exposes methods to GET and SET Reference Map information as per define in DatabaseMappingDescriptor.si.xml file by application.
		*/
		public static final class Map {

			/**
			 Get refer name.
			*/
			public String getRefer();

			/**
			 Get refer to name.
			*/
			public String getReferTo();

		}
	}

		/**
	 	 Exposes methods to GET and SET Reference Map information as per define in DatabaseMappingDescriptor.si.xml file by application.
		*/
		public static final class Index {

			/**
		 	 Get index name.
			*/
			public String getName();

			/**
		 	 Check weather index should be unique or not.
			*/
			public boolean isUnique();
 	
			/**
			 Check weather index contain column or not.
			*/
			public boolean containsColumn(final String column);

			/**
			 Get all columns.
			*/
			public Iterator<String> getColumns();

		}

		/**
	 	 Exposes methods to GET and SET Map information as per define in DatabaseMappingDescriptor.si.xml file by application.
		*/
		public static final class Map {

			/**
		 	 Get map name.
			*/
			public String getMap();

			/**
			 Get map to name.
			*/
			public String getMapTo();

			/**
			 Get getter map method name.
			*/
			public String getGetterMapMethodName();

			/**
		 	 Get setter map method name.
			*/
			public String getSetterMapMethodName();

			/**
			 Get relationship type name.
			*/
			public String getRelationshipType();

			/**
			 Check weather value is load.
			*/
			public boolean isLoad();

		}
	
}

```

## 5. siminov.orm.annotation.Table

```java
/**
 Exposes methods to GET table name as per in POJO Class Annotation by application.
 */
public @interface Table {

	/**
	 Get table name.
	*/
	public String tableName();

}
```

## 6. siminov.orm.annotation.Column

```java
/**
 Exposes methods to GET column names and its properties as per in POJO Class Annotation by application.
 */
public @interface Column {

	/**
	 Get column name.
	*/
	public String columnName();

	/**
	 Get column properties.
	*/
	public Property[] properties() default;

}

```

## 7. siminov.orm.annotation.Property

```java
/**
 Exposes methods to GET properties as per in POJO Class Annotation by application.
 */
public @interface Property {

	/**
	 Get property name.
	*/
	public String name();

	/**
	 Get property value.
	*/
	public String value();

}

```

## 8. siminov.orm.annotation.Index

```java
/**
 Exposes methods to GET index properties as per in POJO Class Annotation by application.
 */
public @interface Index {

	/**
	 Get index name.
	*/
	public String name();

	/**
	 Get index columns.
	*/
	public IndexColumn[] value();

	/**
	 Check if index is unique.
	*/
	public boolean unique();

}

```

## 9. siminov.orm.annotation.IndexColumn

```java
/**
 Exposes methods to GET index column as per in POJO Class Annotation by application.
 */
public @interface IndexColumn {

	/**
	 Get column.
	*/
	public String column();

}

```

## 10. siminov.orm.annotation.Indexes

```java
/**
 Exposes methods to GET indexes properties as per in POJO Class Annotation by application.
 */
public @interface Indexes {

	/**
	 Get index's.
	*/
	public Index[] value();

}

```

## 11. siminov.orm.annotation.Reference

```java
/**
 Exposes methods to GET Reference properties as per in POJO Class Annotation by application.
 */
public @interface Reference {

	/**
	 Get map to.
	*/
	public String mapTo();

	/**
	 Get refer to.
	*/
	public String referTo();

	/**
	 Get on update.	
	*/
	public String onUpdate();

	/**
	 Get on delete.
	*/
	public String onDelete();

}

```

## 12. siminov.orm.annotation.Map

```java
/**
 Exposes methods to GET Map properties as per in POJO Class Annotation by application.
 */
public @interface Map {

	/**
	 Get map to name.
	*/
	public String mapTo();

	/**
	 Get properties.
	*/
	public Property[] properties() default;

}

```