## Drop Database

Database class provides API to drop complete database from an application.

- _**API**_: Drop Database

#### Android - Drop Database API

```java

    public class DatabaseHepler {
		public static void dropDatabase(DatabaseDesriptor) throws DatabaseException;
    }

```

#### iOS - Drop Database API

```objective-c

    + (void)dropDatabase:(SICDatabaseDesriptor* const)databaseDescriptor;

```

#### Windows - Drop Database API

```c#

    public class DatabaseHepler 
    {
		static void DropDatabase(DatabaseDesriptor);
    }

```

#### _**Android Sample**_: Drop Database

```java

    DatabaseDescriptor databaseDescriptor = new Liquor().getDatabaseDescriptor();
	
    try {
		DatabaseHelper.dropDatabase(databaseDescriptor);
    } catch(DatabaseException databaseException) {
		//Log It.
    }
 
```

#### _**iOS Sample**_: Drop Database

```objective-c

    SICDatabaseDescriptor *databaseDescriptor = [[[Liquor alloc] init] getDatabaseDescriptor];
	
    @try {
		[SICDatabaseHelper dropDatabase:databaseDescriptor];
    } @catch(SICDatabaseException *databaseException) {
		//Log It.
    }
 
```


#### _**Windows  Sample**_: Drop Database

```c#

    DatabaseDescriptor databaseDescriptor = new Liquor().GetDatabaseDescriptor();
	
    try 
    {
		DatabaseHelper.DropDatabase(databaseDescriptor);
    } 
    catch(DatabaseException databaseException) 
    {
		//Log It.
    }
 
```
