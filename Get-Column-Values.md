## Get Column Values

#### Android API: Get Column Values

```java

    public final Map<String, Object> getColumnValues() throws DatabaseException;

```

- _Android Sample: Get Column Values_

```java

    Map<String, Object> values = null;
    try {
        values = new Book().getColumnValues();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Column Values

```objective-c

    - (NSMutableDictionary *)getColumnValues;

```

- _iOS Sample: Get Column Values_

```objective-c

    NSMutableDictionary *values = nil;
    @try {
        values = [[[Book alloc] init] getColumnValues];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```


#### Windows API: Get Column Values

```c#

    public IDictionary<String, Object> GetColumnValues();

```

- _Windows Sample: Get Column Values_

```c#

    Dictionary<String, Object> values = null;
    try 
    {
        values = new Book().GetColumnValues();
    } 
    catch(DatabaseException de) 
    {
		//Log it.
    }

```


#### JavaScript API: Get Column Values

```javascript

    - this.getColumnValues = function();
    - this.getColumnValuesAsync = function(callback, transaction);

```

- _JavaScript Sample: Get Column Values_

```javascript

            /** Get Column Values Sample **/

    var values = null;
    try {
        values = new Book().getColumnValues();
    } catch(DatabaseException de) {
		//Log it.
    }

```


```javascript

            /** Get Column Values Async Sample **/

    var callback = new Callback();
    callback.onSuccess = function(columnValues) {

    }

    new Book().getColumnValuesAsync(callback);

```


```javascript

            /** Get Column Values Async Transaction Sample **/

    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var columnValuesCallback = new Callback();
        columnValuesCallback.onSuccess = function(columnValues) {

        }

        new Book().getColumnValuesAsync(columnValuesCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = new Lession().getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);


```