Database and its table creation is automatically handled by Siminov. Table structure is defined using database mapping descriptor.

<p>
Database class also provides API to create table programmatically:


- _**API: Create table programmatically **_
```java
	public void createTable() throws DatabaseException;
```

- _**Example: Create table programmatically **_
```java
	
	Liquor liquor = new Liquor();
	
	try {
		liquor.createTable();
	} catch(DatabaseException databaseException) {
		//Log It
	}
```
