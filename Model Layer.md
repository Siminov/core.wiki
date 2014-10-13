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
 * Exposes methods to GET and SET Library Descriptor information as per define in DatabaseDescriptor.si.xml or LibraryDescriptor.si.xml  file by application.
	<p>
		<pre>
		
Example:
	{@code
	
	<database-mapping-descriptor>
	
	    <!-- General Properties Of Table And Class -->
	    
		    <!-- TABLE_NAME: Mandatory Field -->
		    <!-- CLASS_NAME: Mandatory Field -->
		<entity table_name="name_of_table" class_name="mapped_pojo_class_name">
			
		    <!-- Column Properties Required Under This Table -->
		    
			<!-- Optional Field -->
			
				<!-- VARIABLE_NAME: Mandatory Field -->
				<!-- COLUMN_NAME: Mandatory Field -->
			<attribute column_name="column_name_of_table" variable_name="class_variable_name">
			    
				    <!-- Mandatory Field -->
				<property name="type">java_variable_data_type</property>
				
					<!-- Optional Field (Default is false) -->
				<property name="primary_key">true/false</property>
				
					<!-- Optional Field (Default is false) -->
				<property name="not_null">true/false</property>
				
					<!-- Optional Field (Default is false) -->
				<property name="unique">true/false</property>
				
					<!-- Optional Field -->
				<property name="check">condition_to_be_checked (Eg: variable_name 'condition' value; variable_name > 0)</property>
				
					<!-- Optional Field -->
				<property name="default">default_value_of_column (Eg: 0.1)</property>
			
			</attribute>		
	
			
			
			<!-- Index Properties -->
					
			<!-- Optional Field -->
				<!-- NAME: Mandatory Field -->
				<!-- UNIQUE: Optional Field (Default is false) -->
			<index name="name_of_index" unique="true/false">
				<column>column_name_needs_to_add</column>
			</index>
			
			
			
			<!-- Map Relationship Properties -->
					
			<!-- Optional Field's -->	
			<relationships>
			    
				    <!-- REFER: Mandatory Field -->
				    <!-- REFER_TO: Mandatory Field -->
				<one-to-one refer="class_variable_name" refer_to="map_to_pojo_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
						
						<!-- Optional Field (Default is false) -->
					<property name="load">true/false</property>
				</one-to-one>		
				
					<!-- REFER: Mandatory Field -->
				    <!-- REFER_TO: Mandatory Field -->
				<one-to-many refer="class_variable_name" refer_to="map_to_pojo_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
						
						<!-- Optional Field (Default is false) -->
					<property name="load">true/false</property>
				</one-to-many>		
	
					<!-- REFER: Mandatory Field -->
				    <!-- REFER_TO: Mandatory Field -->
				<many-to-one refer="class_variable_name" refer_to="map_to_pojo_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
						
						<!-- Optional Field (Default is false) -->
					<property name="load">true/false</property>
				</many-to-one>		
	
					<!-- REFER: Mandatory Field -->
				    <!-- REFER_TO: Mandatory Field -->
				<many-to-many refer="class_variable_name" refer_to="map_to_pojo_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
						
						<!-- Optional Field (Default is false) -->
					<property name="load">true/false</property>
				</many-to-many>		
										
			</relationships>
	
		</entity>
	
	</database-mapping-descriptor>	
		
		}
	
		</pre>
	</p>
 *
 */
public class DatabaseMappingDescriptor implements IDescriptor {
	
	/**
	 * Get table name.
	 * @return Name of table.
	 */
	public String getTableName();
	
	
	/**
	 * Set table name as per defined in DatabaseMappingDescriptor.si.xml file.
	 * @param tableName Name of table.
	 */
	public void setTableName(final String tableName);
	
	
	/**
	 * Get POJO class name.
	 * @return POJO class name.
	 */
	public String getClassName();
	
	
	/**
	 * Set POJO class name as per defined in DatabaseMappingDescriptor.si.xml file.
	 * @param className POJO class name.
	 */
	public void setClassName(final String className);
	

	/**
	 * Check whether column exists based on column name.
	 * @param columnName Name of column.
	 * @return TRUE: If column exists, FALSE: If column do not exists.
	 */
	public boolean containsAttributeBasedOnColumnName(final String columnName);
	
	
	/**
	 * Check whether column exists based on variable name.
	 * @param variableName Name of variable.
	 * @return TRUE: If column exists, FALSE: If column do not exists.
	 */
	public boolean containsAttributeBasedOnVariableName(final String variableName);
	
	
	/**
	 * Get column based on column name.
	 * @param columnName Name of column name.
	 * @return Column object.
	 */
	public Attribute getAttributeBasedOnColumnName(final String columnName);
	

	/**
	 * Get column based on variable name.
	 * @param variableName Name of variable.
	 * @return Column object.
	 */
	public Attribute getAttributeBasedOnVariableName(final String variableName);
	
	
	/**
	 * Get all column names.
	 * @return Iterator of all column names.
	 */
	public Iterator<String> getColumnNames();
	
	
	/**
	 * Get all columns.
	 * @return Iterator of all columns.
	 */
	public Iterator<Attribute> getAttributes();
	

	/**
	 * Add column to DatabaseMapping object.
	 * @param attribute Column object.
	 */
	public void addAttribute(final Attribute attribute);
	
	
	/**
	 * Remove column based on variable name.
	 * @param variableName Name of variable.
	 */
	public void removeAttributeBasedOnVariableName(final String variableName);
	
	
	/**
	 * Remove column based on column name.
	 * @param columnName Name of column.
	 */
	public void removeAttributeBasedOnColumnName(final String columnName);
	
	
	/**
	 * Remove column based on column object.
	 * @param attribute Column object which need to be removed.
	 */
	public void removeAttribute(final Attribute attribute);
	
	
	/**
	 * Check whether index exists based in index name.
	 * @param indexName Name of index.
	 * @return TRUE: If index exists, FALSE: If index do not exists.
	 */
	public boolean containsIndex(final String indexName);
	
	
	/**
	 * Get index object based on index name.
	 * @param indexName Name of index.
	 * @return Index object.
	 */
	public Index getIndex(final String indexName);
	
	
	/**
	 * Get all index names.
	 * @return Iterator which contains all index names.
	 */
	public Iterator<String> getIndexNames();
	
	
	/**
	 * Get all indexes.
	 * @return Iterator which contain all indexes.
	 */
	public Iterator<Index> getIndexes();
	
	
	/**
	 * Add index to DatabaseMapping object.
	 * @param index Index object.
	 */
	public void addIndex(final Index index);
	
	
	/**
	 * Remove index object.
	 * @param indexName Name of index.
	 */
	public void removeIndexBasedOnName(final String indexName);
	
	
	/**
	 * Remove index object.
	 * @param index Index object.
	 */
	public void removeIndex(final Index index);
	


	/**
	 * Get iterator of relationship objects. 
	 * @return Relationship objects.
	 */
	public Iterator<Relationship> getRelationships();
	
	
	/**
	 * Get iterator of relationship objects based on refer.
	 * @param refer Name of refer.
	 * @return Relationship object based on refer.
	 */
	public Relationship getRelationshipBasedOnRefer(String refer);
	
	
	/**
	 * Get relationship object based on refer to.
	 * @param referTo Name of refer to.
	 * @return Relationship object based on refer to.
	 */
	public Relationship getRelationshipBasedOnReferTo(String referTo);
	
	
	/**
	 * Get one to one relationship object.
	 * @return Iterator of relationship objects.
	 */
	public Iterator<Relationship> getOneToOneRelationships();
	
	
	/**
	 * Get one to many relationship object.
	 * @return Iterator of relationship objects.
	 */
	public Iterator<Relationship> getOneToManyRelationships();
	
	
	/**
	 * Get many to one relationship object.
	 * @return Iterator of relationship objects.
	 */
	public Iterator<Relationship> getManyToOneRelationships();
	
	
	/**
	 * Get many to many relationship object.
	 * @return Iterator of relationship objects.
	 */
	public Iterator<Relationship> getManyToManyRelationships();
	
	
	/**
	 * Add relationship object.
	 * @param relationship Relationship object.
	 */
	public void addRelationship(Relationship relationship);
	
	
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
	 * Exposes methods to GET and SET Column information as per define in DatabaseMappingDescriptor.si.xml file by application.
	<p>
		<pre>
		
Example:
	{@code

	<database-mapping>
	
		<table table_name="LIQUOR" class_name="siminov.orm.template.model.Liquor">
			
			<column variable_name="liquorType" column_name="LIQUOR_TYPE">
				<property name="type">TEXT</property>
				<property name="primary_key">true</property>
				<property name="not_null">true</property>
				<property name="unique">true</property>
			</column>		
			
	</database-mapping>
	}
	
		</pre>
	</p>
	 *
	 */
	public static class Attribute implements IDescriptor {
		
		
		/**
		 * Get variable name.
		 * @return
		 */
		public String getVariableName();
		
		
		/**
		 * Set variable name as per defined in DatabaseMapping.core.xml file.
		 * @param variableName Name of variable.
		 */
		public void setVariableName(final String variableName);
		
		
		/**
		 * Get column name.
		 * @return Name Of Column. 
		 */
		public String getColumnName();
		
		
		/**
		 * Set column name as per defined in DatabaseMapping.core.xml file.
		 * @param columnName Name of column name.
		 */
		public void setColumnName(final String columnName);
		
		
		/**
		 * Get type of column.
		 * @return Type of column.
		 */
		public String getType();
		
		
		/**
		 * Set type of column as per defined in DatabaseMapping.core.xml file.
		 * @param type Type of column.
		 */
		public void setType(final String type);
		
		
		/**
		 * Get POJO class column getter method name.
		 * @return POJO class column getter method name.
		 */
		public String getGetterMethodName();
		
		
		/**
		 * Set POJO class column getter method name.
		 * @param getMethodName POJO class coumn getter method name. 
		 */
		public void setGetterMethodName(final String getMethodName);
		
		
		/**
		 * Get POJO class column setter method name.
		 * @return POJO class column setter method name.
		 */
		public String getSetterMethodName();
		
		
		/**
		 * Set POJO class column setter method name.
		 * @param setMethodName POJO class column setter method name.
		 */
		public void setSetterMethodName(final String setMethodName);
		
		
		/**
		 * Get default value of column.
		 * @return Default value of column.
		 */
		public String getDefaultValue();
		
		
		/**
		 * Set default value of column as per defined in DatabaseMapping.core.xml file.
		 * @param defaultValue Default value of column.
		 */
		public void setDefaultValue(final String defaultValue);
		
		
		/**
		 * Get check constraint of column.
		 * @return Check constraint of column.
		 */
		public String getCheck();
		
		
		/**
		 * Set check constraint of column as per defined in DatabaseMapping.core.xml file.
		 * @param check Check constraint.
		 */
		public void setCheck(final String check);
		
		/**
		 * Check whether column is primary key.
		 * @return TRUE: If column is primary key, FALSE: If column is not primary key.
		 */
		public boolean isPrimaryKey();
		
		
		/**
		 * Set column as primary key or not.
		 * @param primaryKey TRUE: If column is primary key, FALSE: If column is not primary key.
		 */
		public void setPrimaryKey(final boolean primaryKey);
		
		
		/**
		 * Check whether column is unique or not.
		 * @return TRUE: If column is unique, FALSE: If column is not unique.
		 */
		public boolean isUnique();
		
		
		/**
		 * Set whether column is unique or not.
		 * @param isUnique TRUE: If column is unique, FALSE: If column is not unique
		 */
		public void setUnique(final boolean isUnique);
		
		
		/**
		 * Check whether column value can be not or not.
		 * @return TRUE: If column value can be null, FALSE: If column value can not be null.
		 */
		public boolean isNotNull();
		
		
		/**
		 * Set whether column can be null or not.
		 * @param isNotNull TRUE: If column value can be null, FALSE: If column value can not be null.
		 */
		public void setNotNull(final boolean isNotNull);
		
		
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
	}

	
	/**
	 * Exposes methods to GET and SET Reference Map information as per define in DatabaseMappingDescriptor.si.xml file by application.
	<p>
		<pre>
	
Example:
	{@code
	<index name="LIQUOR_INDEX_BASED_ON_LINK" unique="true">
		<column>HISTORY</column>
	</index>
	}
	
		</pre>
	</p>
	 *
	 */
	public static class Index implements IDescriptor {
		
		/**
		 * Get index name.
		 * @return Index Name.
		 */
		public String getName();
		
		
		/**
		 * Set index name as per defined in DatabaseMapping.core.xml file.
		 * @param name Index Name.
		 */
		public void setName(final String name);
		
		
		/**
		 * Check whether index should be unique or not.
		 * @return TRUE: If index is unique, FALSE: If index is not unqiue.
		 */
		public boolean isUnique();
		
		
		/**
		 * Set whether unqiue is unique or not.
		 * @param unique TRUE: If index is unique, FALSE: If index is not unique.
		 */
		public void setUnique(final boolean unique);
		
		
		/**
		 * Check whether index contain column or not.
		 * @param column Name of column.
		 * @return TRUE: If index contains column, FALSE: If index does not contain column.
		 */
		public boolean containsColumn(final String column);
		
		
		/**
		 * Get all columns.
		 * @return Iterator which contain all columns.
		 */
		public Iterator<String> getColumns();
		
		
		/**
		 * Add column to index.
		 * @param column Name of column.
		 */
		public void addColumn(final String column);
		

		/**
		 * Remove column from index.
		 * @param column Name of column.
		 */
		public void removeColumn(final String column);
		
		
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
	}

	/**
	 * Contains relationship details.
	 */
	public static class Relationship implements IDescriptor {
		
		/**
		 * Get relationship type.
		 * @return Type of relationship.
		 */
		public String getRelationshipType();
		
		
		/**
		 * Set relationship type.
		 * @param relationshipType Type of relationship.
		 */
		public void setRelationshipType(String relationshipType);
		
		
		/**
		 * Get refer.
		 * @return Name of refer.
		 */
		public String getRefer();
		
		
		/**
		 * Set refer.
		 * @param refer Name of refer.
		 */
		public void setRefer(String refer);
		
		
		/**
		 * Get refer to.
		 * @return Name of refer to.
		 */
		public String getReferTo();
		

		/**
		 * Set refer to.
		 * @param referTo Name of refer to.
		 */
		public void setReferTo(String referTo);
		
		
		/**
		 * Get on update.
		 * @return Action on update.
		 */
		public String getOnUpdate();
		
		
		/**
		 * Set on update.
		 * @param onUpdate Action on update.
		 */
		public void setOnUpdate(String onUpdate);
		
		
		/**
		 * Get on delete.
		 * @return Action on delete.
		 */
		public String getOnDelete();
		
		
		/**
		 * Set on delete.
		 * @param onDelete Action on delete.
		 */
		public void setOnDelete(String onDelete);
		
		
		/**
		 * Get getter refer method name.
		 * @return Getter refer method name.
		 */
		public String getGetterReferMethodName();
		
		
		/**
		 * Set getter refer method name.
		 * @param getterReferMethodName Name of getter refer method name.
		 */
		public void setGetterReferMethodName(String getterReferMethodName);
		
		
		/**
		 * Get setter refer method name.
		 * @return Name of setter refer method name.
		 */
		public String getSetterReferMethodName();
		
		
		/**
		 * Set setter refer method name.
		 * @param setterReferMethodName Name of setter refer name.
		 */
		public void setSetterReferMethodName(String setterReferMethodName);
		
		
		/**
		 * Check whether load property value is set to TRUE/FASLE.
		 * @return TRUE: If load property value is set to true; FALSE: If load property value is set to false.
		 */
		public boolean isLoad();
		
		
		/**
		 * Set load property value.
		 * @param load TRUE: If load property value is true; FALSE: If load property value is false.
		 */
		public void setLoad(boolean load);
		
		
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
		 * Get database mapping descriptor object.
		 * @return DatabaseMappingDescriptor object.
		 */
		public DatabaseMappingDescriptor getReferedDatabaseMappingDescriptor();
		
		
		/**
		 * Set refered database mapping descriptor object.
		 * @param referedDatabaseMappingDescriptor DatabaseMappingDescriptor object.
		 */
		public void setReferedDatabaseMappingDescriptor(DatabaseMappingDescriptor referedDatabaseMappingDescriptor);
	}
}

```
