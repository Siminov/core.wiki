## Get Database Descriptor


#### Android API: Get Database Descriptor

```java

    public final DatabaseDescriptor getDatabaseDescriptor() throws DatabaseException;

```

- _Android Sample: Get Database Descriptor_

```java

    try {
        DatabaseDescriptor databaseDescriptor = new Book().getDatabaseDescriptor();
    } catch(DatabaseException databaseException) {
		//Log It.
    }

```

#### iOS API: Get Database Descriptor

```objective-c

    - (SICDatabaseDescriptor *)getDatabaseDescriptor;

```

- _iOS Sample: Get Database Descriptor_

```objective-c

    @try {
        SICDatabaseDescriptor *databaseDescriptor = [[[Book alloc] init] getDatabaseDescriptor];
    } @catch(SICDatabaseException *databaseException) {
		//Log It.
    }

```

#### Windows API: Get Database Descriptor

```c#

    public DatabaseDescriptor GetDatabaseDescriptor();

```

- _Windows Sample: Get Database Descriptor_

```c#

    try 
    {
        DatabaseDescriptor databaseDescriptor = new Book().GetDatabaseDescriptor();
    } 
    catch(DatabaseException databaseException) 
    {
		//Log It.
    }

```


#### JavaScript API: Get Database Descriptor

```javascript

    - this.getDatabaseDescriptor = function();
    - this.getDatabaseDescriptorAsync = function(callback, transaction);

```

- _JavaScript Sample: Get Database Descriptor_

```javascript

            /** Get Database Descriptor Sample **/

    try {
        var databaseDescriptor = new Book().getDatabaseDescriptor();
    } catch(DatabaseException databaseException) {
		//Log It.
    }

```

```javascript

            /** Get Database Descriptor Async Sample **/

    var callback = new Callback();
    callback.onSuccess = function(databaseDescriptor) {

    }

    new Book().getDatabaseDescriptorAsync(callback);

```


```javascript

            /** Get Database Descriptor Async Transaction Sample **/

    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var databaseDescriptorCallback = new Callback();
        databaseDescriptorCallback.onSuccess = function() {

        }

        new Book().getDatabaseDescriptorAsync(databaseDescriptorCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = new Lession().getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);


```