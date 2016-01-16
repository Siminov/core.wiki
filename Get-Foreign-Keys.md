## Get Foreign Keys

#### Android API: Get Foreign Keys

```java

    public final Iterator<String> getForeignKeys() throws DatabaseException;

```

- _Android Sample: Get Foreign Keys_

```java

    Iterator<String> foreignKeys = null;
    try {
        foreignKeys = new Book().getForeignKeys();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Foreign Keys

```objective-c

    - (NSArray *)getForeignKeys;

```

- _iOS Sample: Get Foreign Keys_

```objective-c

    NSArray *foreignKeys = nil;
    @try {
        foreignKeys = [[[Book alloc] init] getForeignKeys];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```

#### Windows API: Get Foreign Keys

```c#

    public IEnumerator<String> GetForeignKeys();

```

- _Windows Sample: Get Foreign Keys_

```c#

    IEnumerator<String> foreignKeys = null;
    try 
    {
        foreignKeys = new Book().GetForeignKeys();
    } 
    catch(DatabaseException de) 
    {
		//Log it.
    }

```


#### JavaScript API: Get Foreign Keys

```javascript

    - this.getForeignKeys = function();
    - this.getForeignKeysAsync = function(callback, transaction);

```

- _JavaScript Sample: Get Foreign Keys_

```javascript

            /** Get Foreign Keys Sample **/

    var foreignKeys = null;
    try {
        foreignKeys = new Book().getForeignKeys();
    } catch(DatabaseException de) {
		//Log it.
    }

```


```javascript

            /** Get Foreign Keys Async Sample **/

    var callback = new Callback();
    callback.onSuccess = function(foreignKeys) {

    }

    new Book().getForeignKeysAsync(callback);

```


```javascript

            /** Get Foreign Keys Async Transaction Sample **/

    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var foreignKeysCallback = new Callback();
        foreignKeysCallback.onSuccess = function() {

        }

        new Book().getForeignKeysAsync(foreignKeysCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = new Lession().getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);


```