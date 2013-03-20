Database class provides following API's to drop index from table.

## 1.

```java
public void dropIndex(final Index index) throws DatabaseException { }
```

<b>Example</b> 

```java
	try {
		new Liquor().dropIndex(indexObject);
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```

## 2.

```java
	public void dropIndex(final String indexName) throws DatabaseException { }
```

<b>Example</b>

```java
	String indexName = "LIQUOR_INDEX_BASED_ON_LINK";
	
	try {
		new Liquor().dropIndex(indexName);
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```

## 3.

```java
	public static void dropIndex(final DatabaseMappingDescriptor databaseMappingDescriptor, final Index index) throws DatabaseException { }
```

<b>Example</b>

```java
	try {
		new Liquor().dropIndex(databaseMappingDescriptorObject, indexObject);
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```

## 4.

```java
	public static void dropIndex(final DatabaseMappingDescriptor databaseMappingDescriptor, final String indexName) throws DatabaseException {
```

<b>Example</b>

```java
	String indexName = "LIQUOR_INDEX_BASED_ON_LINK";
	DatabaseMapping databaseMapping = new Liquor().getDatabaseMapping();
	
	try {
		Database.dropIndex(databaseMapping, indexName);
	} catch(DatabaseException databaseException) {
		//Log It.
	}
	
	}
```
