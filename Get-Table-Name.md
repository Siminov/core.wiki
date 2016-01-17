## Get Table Name

#### Android API: Get Table Name

```java

    public final String getTableName() throws DatabaseException;

```

- _Android Sample: Get Table Name_

```java

    String tableName = null;
    try {
        tableName = new Book().getTableName();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Table Name

```objective-c

    - (NSString *)getTableName;

```

- _iOS Sample: Get Table Name_

```objective-c

    NSString *tableName = nil;
    @try {
        tableName = [[[Book alloc] init] getTableName];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```


#### Windows API: Get Table Name

```c#

    public String GetTableName();

```

- _Windows Sample: Get Table Name_

```c#

    String tableName = null;
    try 
    {
        tableName = new Book().GetTableName();
    } 
    catch(DatabaseException de) 
    {
		//Log it.
    }

```


#### JavaScript API: Get Table Name

```javascript

    - this.getTableName = function();
    - this.getTableNameAsync = function(callback, transaction);

```

- _JavaScript Sample: Get Table Name_

```javascript

            /** Get Table Name Sample **/

    var tableName = null;
    try {
        tableName = new Book().getTableName();
    } catch(DatabaseException de) {
		//Log it.
    }

```


```javascript

            /** Get Table Name Async Sample **/

    var callback = new Callback();
    callback.onSuccess = function(tableName) {

    }

    new Book().getTableNameAsync(callback);

```


```javascript

            /** Get Table Name Async Transaction Sample **/

    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var tableNameCallback = new Callback();
        tableNameCallback.onSuccess = function() {

        }

        new Book().getTableNameAsync(tableNameCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = new Lession().getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);


```
