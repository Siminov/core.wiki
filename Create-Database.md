Siminov handles all creation and initialization of database, it also provides API's to manually create database, based on schema defined in DatabaseDescriptor.si.xml file.

- _**API**_

```
	public class Database {
		public static IDatabase createDatabase(DatabaseDesriptor) throws DatabaseException;
	}

```

- _**Example**_: Manually Creating Database.

```
		DatabaseDescriptor databaseDescriptor = Resources.getInstance().getDatabaseDescriptorBasedOnName(name-of-database);
		
		IDatabase database = null;
		try {
			database = Database.createDatabase(databaseDescriptor);
		} catch(DatabaseException databaseException) {
			//Log It.	
		}


		try {
			database.openOrCreate(database_path + database_name);			
		} catch {
			//Log It.
		}
```

> <b>Note</b>
> - Generally database creation will be automatically handled by siminov, but you above snippet only when you want to handle manually.

