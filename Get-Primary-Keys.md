## Get Primary Keys

#### Android API: Get Primary Keys

```java

    public final Iterator<String> getPrimaryKeys() throws DatabaseException;

```

- _Android Sample: Get Primary Keys_

```java

    Iterator<String> primaryKeys = null;
    try {
        primaryKeys = new Book().getPrimeryKeys();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Primary Keys

```objective-c

    - (NSArray *)getPrimaryKeys;

```

- _iOS Sample: Get Primary Keys_

```objective-c

    NSArray *primaryKeys = nil;
    @try {
        primaryKeys = [[[Book alloc] init] getPrimeryKeys];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```

#### Windows API: Get Primary Keys

```c#

    public IEnumerator<String> GetPrimaryKeys();

```

- _Windows Sample: Get Primary Keys_

```c#

    IEnumerator<String> primaryKeys = null;
    try 
    {
        primaryKeys = new Book().GetPrimeryKeys();
    } 
    catch(DatabaseException de) 
    {
		//Log it.
    }

```



#### JavaScript API: Get Primary Keys

```javascript

    - this.getPrimaryKeys = function();
    - this.getPrimaryKeysAsync = function(callback, transaction);

```

- _JavaScript Sample: Get Primary Keys_

```javascript

            /** Get Primary Keys Sample **/

    var primaryKeys = null;
    try {
        primaryKeys = new Book().getPrimeryKeys();
    } catch(DatabaseException de) {
		//Log it.
    }

```



```javascript

            /** Get Primary Keys Async Sample **/

    var callback = new Callback();
    callback.onSuccess = function(primaryKeys) {

    }

    new Book().getPrimaryKeysAsync(callback);

```


```javascript

            /** Get Primary Keys Async Transaction Sample **/

    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var primaryKeysCallback = new Callback();
        primaryKeysCallback.onSuccess = function() {

        }

        new Book().getPrimaryKeysAsync(primaryKeysCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = new Lession().getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);


```