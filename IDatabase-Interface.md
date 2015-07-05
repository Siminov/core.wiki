## Database Interface

Exposes methods to deal with actual database object. It has methods to open, create, close, and execute query's.

#### Android API: IDatabase Interface

```java

    public interface IDatabase {

	public void openOrCreate(final DatabaseDescriptor databaseDescriptor) throws DatabaseException;

	public void close(final DatabaseDescriptor databaseDescriptor) throws DatabaseException;

	public void executeQuery(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMappingDescriptor, final String query) throws DatabaseException;

	public void executeBindQuery(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMappingDescriptor, final String query, final Iterator<Object> columnValues) throws DatabaseException;

	public Iterator<Map<String, Object>> executeFetchQuery(final DatabaseDescriptor databaseDescriptor, final DatabaseMappingDescriptor databaseMappingDescriptor, final String query) throws DatabaseException;

	public void executeMethod(final String methodName, final Object parameters) throws DatabaseException;

    }

```

#### iOS API: SICDatabase Interface

```objective-c

    @protocol SICIDatabaseImpl <NSObject>

    - (void)openOrCreate:(SICDatabaseDescriptor* const)databaseDescriptor;

    - (void)close:(SICDatabaseDescriptor* const)databaseDescriptor;

    - (void)executeQuery:(SICDatabaseDescriptor* const)databaseDescriptor databaseMappingDescriptor:(SICDatabaseMappingDescriptor* const)databaseMappingDescriptor query:(NSString* const)query;

    - (void)executeBindQuery:(SICDatabaseDescriptor* const)databaseDescriptor databaseMappingDescriptor:(SICDatabaseMappingDescriptor* const)databaseMappingDescriptor query:(NSString* const)query columnValues:(NSEnumerator* const)columnValues;

    - (NSEnumerator*)executeSelectQuery:(SICDatabaseDescriptor* const)databaseDescriptor databaseMappingDescriptor:(SICDatabaseMappingDescriptor* const)databaseMappingDescriptor query:(NSString* const)query;

    -(void)executeMethod:(NSString* const)methodName parameter:(id const)parameter;
 
    @end

```

#### Windows API: IDatabase Interface

```c#

    public interface IDatabase 
    {

	void OpenOrCreate(DatabaseDescriptor databaseDescriptor);

	void Close(DatabaseDescriptor databaseDescriptor);

	void ExecuteQuery(DatabaseDescriptor databaseDescriptor, DatabaseMappingDescriptor databaseMappingDescriptor, String query);

	void ExecuteBindQuery(DatabaseDescriptor databaseDescriptor, DatabaseMappingDescriptor databaseMappingDescriptor, String query, IEnumerator<Object> columnValues);

	IEnumerator<IDictionary<String, Object>> ExecuteFetchQuery(DatabaseDescriptor databaseDescriptor, DatabaseMappingDescriptor databaseMappingDescriptor, String query);

	void ExecuteMethod(String methodName, Object parameters);

    }

```


###### 1. Open Or Create - openOrCreate(Path)
Open/Create the database through Database Descriptor. By default add **CREATE_IF_NECESSARY** flag so that if database does not exist it will create.

**Android Sample: Open Or Create**

```java

    DatabaseDescriptor databaseDescriptor = ResourceManager.getInstance().getDatabaseDescriptorBasedOnName(database-descriptor-name);
    IDatabase database = null;
		
    try {
		database = Database.createDatabase(databaseDescriptor);
    } catch(DatabaseException databaseException) {
		//Log It.
    }


    try {
		database.openOrCreate(databasePath + databaseDescriptor.getDatabaseName());			
    } catch(DatabaseException databaseException) {
		// Log It.
    }

```

###### 2. Close - close()
Close the existing opened database through Database Descriptor.

**Android Sample: Close**

```java

    DatabaseDescriptor databaseDescriptor = ResourceManager.getInstance().getDatabaseDescriptorBasedOnName(database-descriptor-name);
    IDatabase database = null;
		
    try {
		database = Database.createDatabase(databaseDescriptor);
    } catch(DatabaseException databaseException) {
		//Log It.
    }


    try {
		database.close();
    } catch(DatabaseException databaseException) {
		// Log It.
    }

```

###### 3. Execute Query - executeQuery(Query)

Execute a single SQL statement that is NOT a SELECT or any other SQL statement that returns data. It has no
means to return any data (such as the number of affected rows). Instead, you're encouraged to use insert, update, delete, when possible.

**Example**

```java

    DatabaseDescriptor databaseDescriptor = ResourceManager.getInstance().getDatabaseDescriptorBasedOnName(database-descriptor-name);
    IDatabase database = null;
		
    try {
		database = Database.createDatabase(databaseDescriptor);
    } catch(DatabaseException databaseException) {
		//Log It.
    }


    try {
		database.executeQuery(Query);
    } catch(DatabaseException databaseException) {
		// Log It.
    }

```

###### 4. Execute Bind Query - executeBindQuery(Query, Column Values)

A pre-compiled statement that can be reused. The statement cannot return multiple rows, but 1x1 result sets are allowed.

**Example**

```java

    DatabaseDescriptor databaseDescriptor = ResourceManager.getInstance().getDatabaseDescriptorBasedOnName(database-descriptor-name);
    IDatabase database = null;
		
    try {
		database = Database.createDatabase(databaseDescriptor);
    } catch(DatabaseException databaseException) {
		//Log It.
    }

    try {
		database.executeBindQuery(Query, Column Values);
    } catch(DatabaseException databaseException) {
		// Log It.
    }

```

###### 5. Execute Fetch Query - executeFetchQuery(Query)

Query the given table, returning a Cursor over the result set.

**Example**

```java

    DatabaseDescriptor databaseDescriptor = ResourceManager.getInstance().getDatabaseDescriptorBasedOnName(database-descriptor-name);
    IDatabase database = null;
		
    try {
		database = Database.createDatabase(databaseDescriptor);
    } catch(DatabaseException databaseException) {
		//Log It.
    }

    try {
		database.executeFetchQuery(Query);
    } catch(DatabaseException databaseException) {
		// Log It.
    }

```

###### 6. Execute Method - executeMethod(Method Name, Parameters)
Executes the method on database object.

**Example**

```java

    DatabaseDescriptor databaseDescriptor = ResourceManager.getInstance().getDatabaseDescriptorBasedOnName(database-descriptor-name);
    IDatabase database = null;
		
    try {
		database = Database.createDatabase(databaseDescriptor);
    } catch(DatabaseException databaseException) {
		//Log It.
    }


    try {
		database.executeMethod(Method Name, Parameters);
    } catch(DatabaseException databaseException) {
		// Log It.
    }

```
