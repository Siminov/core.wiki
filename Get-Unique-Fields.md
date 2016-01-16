## Get Unique Fields

#### Android API: Get Unique Fields

```java

    public final Iterator<String> getUniqueFields() throws DatabaseException;

```

- _Android Sample: Get Unique Fields_

```java

    Iterator<String> uniqueFields = null;
    try {
        uniqueFields = new Book().getUniqueFields();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Unique Fields

```objective-c

    - (NSArray *)getUniqueFields;

```

- _iOS Sample: Get Unique Fields_

```objective-c

    NSArray *uniqueFields = nil;
    @try {
        uniqueFields = [[[Book alloc] init] getUniqueFields];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```


#### Windows API: Get Unique Fields

```c#

    public IEnumerator<String> GetUniqueFields();

```

- _Windows Sample: Get Column Names_

```c#

    IEnumerator<String> uniqueFields = null;
    try 
    {
        uniqueFields = new Book().GetUniqueFields();
    } 
    catch(DatabaseException de) 
    {
		//Log it.
    }

```


#### JavaScript API: Get Unique Fields

```javascript

    this.getUniqueFields = function();
    this.getUniqueFieldsAsync = function(callback, transaction);

```

- _JavaScript Sample: Get Column Names_

```javascript

            /** Get Unique Fields Sample **/

    var uniqueFields = null;
    try {
        uniqueFields = new Book().getUniqueFields();
    } catch(DatabaseException de) {
		//Log it.
    }

```


```javascript

            /** Get Unique Fields Async Sample **/

    var callback = new Callback();
    callback.onSuccess = function(uniqueFields) {

    }

    new Book().getUniqueFieldsAsync(callback);

```


```javascript

            /** Get Unique Fields Async Transaction Sample **/

    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var uniqueFieldsCallback = new Callback();
        uniqueFieldsCallback.onSuccess = function() {

        }

        new Book().getUniqueFieldsAsync(uniqueFieldsCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = new Lession().getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);


```