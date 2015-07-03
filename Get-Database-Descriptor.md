## Get Database Descriptor


#### Android API: Get Database Descriptor

```java

    public final DatabaseDescriptor getDatabaseDescriptor() throws DatabaseException;

```

- Android Sample: Get Database Descriptor

```java

    try {
		DatabaseDescriptor databaseDescriptor = new Liquor().getDatabaseDescriptor();
    } catch(DatabaseException databaseException) {
		//Log It.
    }

```

## iOS API: Get Database Descriptor

```objective-c

    - (SICDatabaseDescriptor *)getDatabaseDescriptor;

```

- iOS Sample: Get Database Descriptor

```objective-c

    @try {
		SICDatabaseDescriptor *databaseDescriptor = [[[Liquor alloc] init] getDatabaseDescriptor];
    } @catch(SICDatabaseException *databaseException) {
		//Log It.
    }

```

#### Windows API: Get Database Descriptor

```c#

    public DatabaseDescriptor GetDatabaseDescriptor();

```

- Windows Sample: Get Database Descriptor

```c#

    try 
    {
		DatabaseDescriptor databaseDescriptor = new Liquor().GetDatabaseDescriptor();
    } 
    catch(DatabaseException databaseException) 
    {
		//Log It.
    }

```