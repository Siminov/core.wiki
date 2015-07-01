## Create Table

Database and its table creation is handled by Core itself. Table structure is defined using database mapping descriptor file.

Database class also provides API to create table programmatically:


#### Android API: Create Table

```java

    public void createTable() throws DatabaseException;

```

- Example: Create table programmatically
```java
	
	Liquor liquor = new Liquor();
	
	try {
		liquor.createTable();
	} catch(DatabaseException databaseException) {
		//Log It
	}
```
