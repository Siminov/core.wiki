There are two ways to create index.

## Define Index Structure Using DatabaseMappingDescriptor.si.xml file

```xml
<database-mapping>

	<table table_name="LIQUOR" class_name="siminov.orm.template.model.Liquor">

		<index name="LIQUOR_INDEX_BASED_ON_LINK" unique="true">
			<column>HISTORY</column>
		</index>
									
	</table>

</database-mapping>			
```

## Creating Index Programmatically

Database class provides few API's two create index programmatically

- 1.

```java
public static final void createIndex(final DatabaseMappingDescriptor databaseMapping, final Index index) throws DatabaseException;
```

<b>Example</b>

```java
	DatabaseMapping.Index indexOnLiquor = databaseMapping.new Index();
	indexOnLiquor.setName("LIQUOR_INDEX_BASED_ON_LINK");
	indexOnLiquor.setUnique(true);
	
	//Add Columns on which we need index.
	indexOnLiquor.addColumn("LINK");

	DatabaseMapping databaseMapping = new Liquor().getDatabaseMapping();

	try {
		Database.createIndex(databaseMapping, indexOnLiquor);
	} catch(DatabaseException databaseException) {
		//Log It.
	}

```

- 2.

```java
public static final void createIndex(final DatabaseMappingDescriptor databaseMapping, final String indexName, final Iterator<String> columnNames, final boolean isUnique) throws DatabaseException;
```

<b>Example</b>

```java
	String indexName = "LIQUOR_INDEX_BASED_ON_LINK";
	boolean isUnique = true;
	
	Collection<String> columnNames = new ArrayList<String>();
	columnNames.add("LINK");
	
	try {
		new Liquor().createIndex(indexName, columnNames.iterator(), isUnique);
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```

- 3. 

```java
public void createIndex(final Index index) throws DatabaseException;
```

<b>Example</b>

```java 
	DatabaseMapping.Index indexOnLiquor = databaseMapping.new Index();
	indexOnLiquor.setName("LIQUOR_INDEX_BASED_ON_LINK");
	indexOnLiquor.setUnique(true);
	
	//Add Columns on which we need index.
	indexOnLiquor.addColumn("LINK");

	try {
		new Liquor().createIndex(indexOnLiquor);
	} catch(DatabaseException databaseException) {
		//Log It.
	}

```

- 4. 

```java
public void createIndex(final String indexName, final Iterator<String> columnNames, final boolean isUnique) throws DatabaseException;
```

<b>Example</b>

```java
	String indexName = "LIQUOR_INDEX_BASED_ON_LINK";
	boolean isUnique = true;
	
	Collection<String> columnNames = new ArrayList<String>();
	columnNames.add("LINK");
	
	try {
		new Liquor().createIndex(indexName, columnNames.iterator(), isUnique);
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```

