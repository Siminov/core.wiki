There are three ways to create table in database.

## 1. Defining table structure using DatabaseMappingDescriptor.si.xml file

- _**Example: Siminov Template Application - Liquor.si.xml**_
```xml

<database-mapping>

	<table table_name="LIQUOR" class_name="siminov.orm.template.model.Liquor">
		
		<column variable_name="liquorType" column_name="LIQUOR_TYPE">
			<property name="type">java.lang.String</property>
			<property name="primary_key">true</property>
			<property name="not_null">true</property>
			<property name="unique">true</property>
		</column>		

		<column variable_name="description" column_name="DESCRIPTION">
			<property name="type">java.lang.String</property>
		</column>

		<column variable_name="history" column_name="HISTORY">
			<property name="type">java.lang.String</property>
		</column>

		<column variable_name="link" column_name="LINK">
			<property name="type">java.lang.String</property>
			<property name="default">www.wikipedia.org</property>
		</column>

		<column variable_name="alcholContent" column_name="ALCHOL_CONTENT">
			<property name="type">java.lang.String</property>
		</column>

		<index name="LIQUOR_INDEX_BASED_ON_LINK" unique="true">
			<column>HISTORY</column>
		</index>

		<relationships>

		    <one-to-many refer="liquorBrands" refer_to="siminov.orm.template.model.LiquorBrand" on_update="cascade" on_delete="cascade">
				<property name="load">true</property>
		    </one-to-many>		
		    
		</relationships>
											
	</table>

</database-mapping>		

```

## 2. Defining table structure using Annotations

- _**Example: Siminov Template Application - Liquor Class**_

```java
@Table(tableName=Liquor.TABLE_NAME)
@Indexes({
	@Index(name="LIQUOR_INDEX_BASED_ON_LINK", unique=true, value={
		@IndexColumn(column=Liquor.LINK)
	}), 
})
public class Liquor extends Database implements Serializable {
	
	@Column(columnName=LIQUOR_TYPE,
			properties={
				@Property(name=Property.PRIMARY_KEY, value="true"),
				@Property(name=Property.NOT_NULL, value="true"), 
				@Property(name=Property.UNIQUE, value="true")
				})
	private String liquorType = null;
	
	@Column(columnName=DESCRIPTION)
	private String description = null;
	
	@Column(columnName=HISTORY)
	private String history = null;

	@Column(columnName=LINK,
			properties={
				@Property(name=Property.DEFAULT, value="www.wikipedia.org")
				})
	private String link = null;
	
	@Column(columnName=ALCHOL_CONTENT)
	private String alcholContent = null;

	@OneToMany(onUpdate="cascade", onDelete="cascade", 
			properties={
				@RelationshipProperty(name=RelationshipProperty.LOAD, value="true")
		})
	private ArrayList<LiquorBrand> liquorBrands = null;

}
```

## 3. Creating table programmatically

- _**Example: Siminov Template Application - Creating Liquor Table**_

```java
DatabaseMapping databaseMapping = new DatabaseMapping();
databaseMapping.setTableName("LIQUOR");
databaseMapping.setClassName(Liquor.class.getName());

//Add Liquor Type.
DatabaseMapping.Column liquorType = databaseMapping.new Column();
liquorType.setVariableName("liquorType");
liquorType.setColumnName("LIQUOR_TYPE");

liquorType.setType("TEXT");

liquorType.setPrimaryKey(true);
liquorType.setNotNull(true);
liquorType.setUnique(false);

liquorType.setGetterMethodName("getLiquorType");
liquorType.setSetterMethodName("setLiquorType");

databaseMapping.addColumn(liquorType);

//Add Liquor Description.
DatabaseMapping.Column description = databaseMapping.new Column();
description.setVariableName("description");
description.setColumnName("DESCRIPTION");

description.setType("TEXT");

description.setGetterMethodName("getDescription");
description.setSetterMethodName("setDescription");

databaseMapping.addColumn(description);

//Add History.
DatabaseMapping.Column history = databaseMapping.new Column();
history.setVariableName("history");
history.setColumnName("HISTORY");

history.setType("TEXT");

history.setGetterMethodName("getHistory");
history.setSetterMethodName("setHistory");

databaseMapping.addColumn(history);

//Add Link.
DatabaseMapping.Column link = databaseMapping.new Column();
link.setVariableName("history");
link.setColumnName("HISTORY");

link.setType("TEXT");
link.setDefault("www.wikipedia.org");

link.setGetterMethodName("getLink");
link.setSetterMethodName("setLink");

databaseMapping.addColumn(link);

//Add Alchol Content.
DatabaseMapping.Column alcholContent = databaseMapping.new Column();
alcholContent.setVariableName("alcholContent");
alcholContent.setColumnName("ALCHOL_CONTENT");

alcholContent.setType("TEXT");

alcholContent.setGetterMethodName("getAlcholContent");
alcholContent.setSetterMethodName("setAlcholContent");

databaseMapping.addColumn(alcholContent);

//Create Index On Liquor table.
DatabaseMapping.Index indexOnLiquor = databaseMapping.new Index();
indexOnLiquor.setName("LIQUOR_INDEX_BASED_ON_LINK");
indexOnLiquor.setUnique(true);

//Add Columns on which we need index.
indexOnLiquor.addColumn("LINK");

databaseMapping.addIndex(indexOnLiquor);

Collection<DatabaseMapping> databaseMappings = new ArrayList<DatabaseMapping> ();
databaseMappings.add(databaseMapping);

try {
	Database.createTables(databaseMappings.iterator());
} catch(DatabaseException databaseException) {
	//Log It.
}

```


## Create Table API's - Database Class

###### 1.

```java
public static final void createTables(final Iterator<DatabaseMappingDescriptor> databaseMappings) throws DatabaseException;

```
- _**Example**_

```java
DatabaseDescriptor databaseDescriptor = Resources.getInstance().getDatabaseDescriptorBasedOnName(name-of-database);

try {
	Database.createTables(databaseDescriptor.orderedDatabaseMappings());			
} catch(DatabaseException databaseException) {
	\\Log It.
}
```

###### 2.

```java

	public static final void createTable(final DatabaseMappingDescriptor databaseMapping) throws DatabaseException;

```

- _**Example**_: Creating Liquor Table Programmatically

```java
	//Defines structure for Liquor table.
	DatabaseMapping databaseMapping = new DatabaseMapping();
	databaseMapping.setTableName("LIQUOR");
	databaseMapping.setClassName(Liquor.class.getName());

	//Add Liquor Type.
	DatabaseMapping.Column liquorType = databaseMapping.new Column();
	liquorType.setVariableName("liquorType");
	liquorType.setColumnName("LIQUOR_TYPE");
	
	liquorType.setType("TEXT");
		
	liquorType.setPrimaryKey(true);
	liquorType.setNotNull(true);
	liquorType.setUnique(false);
	
	liquorType.setGetterMethodName("getLiquorType");
	liquorType.setSetterMethodName("setLiquorType");
	
	databaseMapping.addColumn(liquorType);
	
	//Add Liquor Description.
	DatabaseMapping.Column description = databaseMapping.new Column();
	description.setVariableName("description");
	description.setColumnName("DESCRIPTION");

	description.setType("TEXT");
	
	description.setGetterMethodName("getDescription");
	description.setSetterMethodName("setDescription");
	
	databaseMapping.addColumn(description);

	//Add History.
	DatabaseMapping.Column history = databaseMapping.new Column();
	history.setVariableName("history");
	history.setColumnName("HISTORY");

	history.setType("TEXT");
	
	history.setGetterMethodName("getHistory");
	history.setSetterMethodName("setHistory");
	
	databaseMapping.addColumn(history);

	//Add Link.
	DatabaseMapping.Column link = databaseMapping.new Column();
	link.setVariableName("history");
	link.setColumnName("HISTORY");

	link.setType("TEXT");
	link.setDefault("www.wikipedia.org");
	
	link.setGetterMethodName("getLink");
	link.setSetterMethodName("setLink");
	
	databaseMapping.addColumn(link);

	//Add Alchol Content.
	DatabaseMapping.Column alcholContent = databaseMapping.new Column();
	alcholContent.setVariableName("alcholContent");
	alcholContent.setColumnName("ALCHOL_CONTENT");

	alcholContent.setType("TEXT");
	
	alcholContent.setGetterMethodName("getAlcholContent");
	alcholContent.setSetterMethodName("setAlcholContent");
	
	databaseMapping.addColumn(alcholContent);
	
	//Create Index On Liquor table.
	DatabaseMapping.Index indexOnLiquor = databaseMapping.new Index();
	indexOnLiquor.setName("LIQUOR_INDEX_BASED_ON_LINK");
	indexOnLiquor.setUnique(true);
	
	//Add Columns on which we need index.
	indexOnLiquor.addColumn("LINK");
	
	databaseMapping.addIndex(indexOnLiquor);
	
	try {
		Database.createTables(databaseMapping);
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```

