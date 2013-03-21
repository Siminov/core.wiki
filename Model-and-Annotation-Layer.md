It holds Model POJO classes and Annotation defination required for database mapping descriptor.

## 1. siminov.orm.model.ApplicationDescriptor

```java
/**
 Exposes methods to GET and SET Application Descriptor information as per define in ApplicationDescriptor.si.xml file by application.
*/
public final class ApplicationDescriptor {

	/**
	 Get Application Descriptor Name as per defined in ApplicationDescriptor.si.xml file.
	*/
	public String getName();

	/**
	 Set Description of Application as per defined in ApplicationDescriptor.si.xml file.
	*/
	public String getDescription();

	/**
	 Get Version of Application as per defined in ApplicationDescriptor.si.xml file.
	*/
	public double getVersion();

	/**
	 Check weather database needed by application or not.
	*/
	public boolean isDatabaseNeeded();

	/**
	 Check weather database descriptor exists in Resources or not.
	*/
	public boolean containsDatabaseDescriptor(final DatabaseDescriptor databaseDescriptor);

	/**
	 Check weather database descriptor exists in Resources or not, based on database descriptor path.
	*/
	public boolean containsDatabaseDescriptorBasedOnPath(final String containDatabaseDescriptorPath);

	/**
	 Check weather database descriptor exists in Resources or not, based on Database Descriptor name.
	*/
	public boolean containsDatabaseDescriptorBasedOnName(final String databaseDescriptorName);

	/**
	 Get Database Descriptor based on Database Descriptor Name.
	*/
	public DatabaseDescriptor getDatabaseDescriptorBasedOnName(final String databaseDescriptorName);

	/**
	 Get Database Descriptor based on Database Descriptor Path.
	public DatabaseDescriptor getDatabaseDescriptorBasedOnPath(final String databaseDescriptorPath);

	/**
	 Get all database descriptor paths as per contained in ApplicationDescriptor.si.xml file.
	*/
	public Iterator<String> getDatabaseDescriptorPaths();

	/**
	 Get all database descriptor names as per needed by application.
	*/
	public Iterator<String> getDatabaseDescriptorNames();

	/**
	 Get all database descriptor objects contains by Siminov.
	*/
	public Iterator<DatabaseDescriptor> getDatabaseDescriptors();

	/**
	 Get all database descriptor objects in sorted order.
	*/
	public Iterator<DatabaseDescriptor> orderedDatabaseDescriptors();

	/**
	 It defines the behaviour of SIMINOV. (Should siminov load all database mapping at initialization or on demand).
	*/
	public boolean doLoadInitially();

	/**
	 Get all event handlers as per defined in ApplicationDescriptor.si.xml file.
	*/
	public  Iterator<String> getEvents();

}

```

## 2. siminov.orm.model.DatabaseDescriptor

```java
/**
 Exposes methods to GET and SET Database Descriptor information as per define in DatabaseDescriptor.si.xml file by application.
*/
public final class DatabaseDescriptor {
	/**
	 Get database descriptor name as defined in DatabaseDescriptor.si.xml file.
	*/
	public String getDatabaseName();

	/**
	 Get description as per defined in DatabaseDescriptor.si.xml file.
	*/
	public String getDescription();

	/**
	 Get database implementer class name as per defined in DatabaseDescriptor.si.xml file.
	*/
	public String getDatabaseImplementer();

	/**
	 Get password.
	*/
	public String getPassword();

	/**
	 Check weather database implementer class defined in DatabaseDescritor.si.xml file or not.
	*/
	public boolean isDatabaseImplementer();

	/**
	 Check weather database needs to be stored on SDCard or not.
	*/
	public boolean isExternalStorageEnable();

	/**
	 Check weather database transactions to make multi-threading safe or not.
	*/
	public boolean isLockingRequired();

	/**
	 Check weather database mapping object exists or not, based on table name.
	*/
	public boolean containsDatabaseMappingBasedOnTableName(final String tableName);





	/**
	 Check weather database mapping object exists or not, based on POJO class name.
	*/
	public boolean containsDatabaseMappingBasedOnClassName(final String className);

	/**
	 Get all database mapping paths as per defined in DatabaseDescriptor.si.xml file.
	*/
	public Iterator<String> getDatabaseMappingPaths();

	/**
	 Get all database mapping objects contained.
	*/
	public Iterator<DatabaseMappingDescriptor> getDatabaseMappings();

	/**
	 Get database mapping object based on table name.
	*/
	public DatabaseMappingDescriptor getDatabseMappingBasedOnTableName(final String tableName);

	/**
	 Get database mapping object based on POJO class name.
	*/
	public DatabaseMappingDescriptor getDatabseMappingBasedOnClassName(final String className);

	/**
	 Get database mapping object based on path.
	*/
	public DatabaseMappingDescriptor getDatabseMappingBasedOnPath(final String databaseMappingPath);

	/**
	 Get all database mapping objects in sorted order. The order will be as per defined in DatabaseDescriptor.si.xml file.
	*/
	public Iterator<DatabaseMappingDescriptor> orderedDatabaseMappings();

	/**
	 Check weather library exists or not based on library name provided.
	*/
	public boolean containsLibraryBasedOnName(final String libraryName);

	/**
	 Check weather library exists or not based on library path provided.
	*/
	public boolean containsLibraryBasedOnPath(final String libraryPath);



	/**
	 Get all library paths as per defined in DatabaseDescriptor.si.xml file.
	*/
	public Iterator<String> getLibraryPaths();

	/**
	 Get all library descriptor paths contained.
	*/
	public Iterator<LibraryDescriptor> getLibraryDescriptors();

	/**
	 Get all library descriptor objects in sorted order as per defined in DatabaseDescriptor.si.xml file.
	*/
	public Iterator<LibraryDescriptor> orderedLibraryDescriptors();

	/**
	 Get library descriptor object based on library descriptor path.
	*/
	public LibraryDescriptor getLibraryDescriptorBasedOnPath(final String libraryPath);

	/**
	 Check weather library is needed by Database Descriptor or not.
	*/
	public boolean isLibrariesNeeded();

}

```

## 3. siminov.orm.model.LibraryDescriptor

```java
/**
 Exposes methods to GET and SET Library Descriptor information as per define in LibraryDescriptor.si.xml file by application.
*/
public final class LibraryDescriptor {

	/**
	 Get library name.
	*/
	public String getName();

	/**
	 Get descriptor as per defined in LibraryDescriptor.si.xml
	*/
	public String getDescriptor();

	/**
	 Check weather database mapping object exists or not, based on table name.
	*/
	public boolean containsDatabaseMappingBasedOnTableName(final String tableName);

	/**
	 Check weather database mapping object exists or not, based on POJO class name.
	*/
	public boolean containsDatabaseMappingBasedOnClassName(final String className);

	/**
	 Get all database mapping paths as per defined in DatabaseDescriptor.si.xml file.
	*/
	public Iterator<String> getDatabaseMappingPaths();

	/**
	 Get all database mapping objects contained.
	*/
	public Iterator<DatabaseMappingDescriptor> getDatabseMappings();

	/**
	 Get database mapping object based on table name.
	*/
	public DatabaseMappingDescriptor getDatabseMappingBasedOnTableName(final String tableName);

	/**
	 Get database mapping object based on POJO class name.
	*/
	public DatabaseMappingDescriptor getDatabseMappingBasedOnClassName(final String className);


	/**
	 Get database mapping object based on path.
	*/
	public DatabaseMappingDescriptor getDatabseMappingBasedOnPath(final String libraryDatabaseMappingPath);

	/**
	 Get all database mapping objects in sorted order. The order will be as per defined in DatabaseDescriptor.si.xml file.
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
