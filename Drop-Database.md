Database class provides API to drop complete database from an application.

- _**API**_: Drop Database

```java
	public class DatabaseHepler {
		public static void dropDatabase(DatabaseDesriptor) throws DatabaseException;
	}
```

- _**Example**_: Siminov Template Application

```java
	DatabaseDescriptor databaseDescriptor = new Liquor().getDatabaseDescriptor();
	
	try {
		DatabaseHelper.dropDatabase(databaseDescriptor);
	} catch(DatabaseException databaseException) {
		//Log It.
	} 
```

