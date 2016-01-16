## Get Column Names

#### Android API: Get Column Names

```java

    public final Iterator<String> getColumnNames() throws DatabaseException;

```

- _Android Sample: Get Column Names_

```java

    String[] columnNames = null;
    try {
        columnNames = new Book().getColumnNames();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Column Names

```objective-c

    - (NSEnumerator *)getColumnNames;

```

- _iOS Sample: Get Column Names_

```objective-c

    NSArray *columnNames = nil;
    @try {
        columnNames = [[[Book alloc] init] getColumnNames];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```


#### Windows API: Get Column Names

```c#

    public IEnumerator<String> GetColumnNames();

```

- _Windows Sample: Get Column Names_

```c#

    IEnumerator<String> columnNames = null;
    try 
    {
        columnNames = new Book().GetColumnNames();
    } 
    catch(DatabaseException de) 
    {
		//Log it.
    }

```


#### JavaScript API: Get Column Names

```javascript

    - this.getColumnNames = function();
    - this.getColumnNamesAsync = function(callback, transaction);

```

- _JavaScript Sample: Get Column Names_

```javascript

            /** Get Column Names Sample **/

    var columnNames = null;
    try {
        columnNames = new Book().getColumnNames();
    } catch(DatabaseException de) {
		//Log it.
    }

```


```javascript
 
            /** Get Table Name Async Sample **/

    var callback = new Callback();
    callback.onSuccess = function(columNames) {

    }

    new Book().getColumnNamesAsync(callback);

```


```javascript

            /** Get Table Name Async Transaction Sample **/

    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var tableNamesCallback = new Callback();
        tableNamesCallback.onSuccess = function() {

        }

        new Book().getTableNamesAsync(tableNamesCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = new Lession().getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);


```