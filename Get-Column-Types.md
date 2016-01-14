## Get Column Types

#### Android API: Get Column Types

```java

    public final Map<String, String> getColumnTypes() throws DatabaseException;

```

- _Android Sample: Get Column Types_

```java

    Map<String, String> columnTypes = null;
    try {
        columnTypes = new Book().getColumnTypes();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Column Types

```objective-c

    - (NSMutableDictionary *)getColumnTypes;

```


- _iOS Sample: Get Column Types_

```objective-c

    NSMutableDictionary *columnTypes = nil;
    @try {
        columnTypes = [[[Book alloc] init] getColumnTypes];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```

#### Windows API: Get Column Types

```c#

    public IDictionary<String, String> GetColumnTypes();

```

- _Windows Sample: Get Column Types_

```c#

    IDictionary<String, String> columnTypes = null;
    try 
    {
        columnTypes = new Book().GetColumnTypes();
    } 
    catch(DatabaseException de) 
    {
		//Log it.
    }

```



#### JavaScript API: Get Column Types

```javascript

    - this.getColumnTypes = function();
    - this.getColumnTypesAsync = function(callback, transaction);

```

- _JavaScript Sample: Get Column Types_

```javascript

    var columnTypes = null;
    try {
        columnTypes = new Book().getColumnTypes();
    } catch(DatabaseException de) {
		//Log it.
    }

```


```javascript

    var callback = new Callback();
    callback.onSuccess = function(columnTypes) {

    }

    new Book().getColumnTypesAsync(callback);

```


```javascript

    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var columnTypesCallback = new Callback();
        columnTypesCallback.onSuccess = function() {

        }

        new Book().getDatabaseDescriptorAsync(columnTypesCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = new Lession().getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);


```
