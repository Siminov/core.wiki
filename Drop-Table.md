Database class provides following API's to drop a table.

## 1.

```java
	public void dropTable() throws DatabaseException;
```

<b>Example</b>: Drop Liquor Table Through Liquor Class Object

```java
	try {
		new Liquor().dropTable();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```

## 2.

```java
public static final void dropTable(final DatabaseMappingDescriptor databaseMapping) throws DatabaseException;
```

<b>Example</b>: Drop Liquor Table Using Static API Of Database.

```java
	DatabaseMapping databaseMapping = new Liquor().getDatabaseMapping();
	
	try {
		Database.dropTable(databaseMapping);
	} catch(DatabaseException databaseException) {
		//Log It.
	}

```