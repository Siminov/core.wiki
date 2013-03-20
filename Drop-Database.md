Database class provides API to drop complete database of an application.

- _**API**_: Drop Database

```java
		public class Database {
			public static void dropDatabase(DatabaseDesriptor) throws DatabaseException;
		}
```

- _**Example**_: Siminov Template Application

```java
	DatabaseDescriptor databaseDescriptor = new Liquor().getDatabaseDescriptor();
	
	try {
		Database.dropDatabase(databaseDescriptor);
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```

