Database and its table creation is automatically handled by Siminov. Table structure is defined using database mapping descriptor.

<p>
Database class also provides API to create table programmatically:


- _API: Create table programmatically
```java
	public void createTable() throws DatabaseException;
```

- _Example: Create table programmatically
```java
	
	Liquor liquor = new Liquor();
	
	try {
		liquor.createTable();
	} catch(DatabaseException databaseException) {
		//Log It
	}
```
