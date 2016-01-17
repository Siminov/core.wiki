## Get Entity Descriptor

#### Android API: Get Entity Descriptor

```java

    public final EntityDescriptor getEntityDescriptor() throws DatabaseException;

```

- _Android Sample: Get Entity Descriptor_

```java

    EntityDescriptor entityDescriptor = null;
    try {
        entityDescriptor = new Book().getEntityDescriptor();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Entity Descriptor

```objective-c

    - (SICEntityDescriptor *)getEntityDescriptor;

```

- _iOS Sample: Get Entity Descriptor_

```objective-c

    SICEntityDescriptor *entityDescriptor = nil;
    @try {
        entityDescriptor = [[[Book alloc] init] getEntityDescriptor];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```

#### Windows API: Get Entity Descriptor

```c#

    public EntityDescriptor GetEntityDescriptor();

```

- _Windows Sample: Get Entity Descriptor_

```c#

    EntityDescriptor entityDescriptor = null;
    try 
    {
        entityDescriptor = new Book().GetEntityDescriptor();
    } 
    catch(DatabaseException de) 
    {
		//Log it.
    }

```



#### JavaScript API: Get Entity Descriptor

```javascript

    - this.getEntityDescriptor = function() {}
    - this.getEntityDescriptorAsync = function(callback, transaction) {}

```

- _JavaScript Sample: Get Entity Descriptor_

```javascript

            /** Get Entity Descriptor Sample **/

    var entityDescriptor = null;
    try 
    {
        entityDescriptor = new Book().getEntityDescriptor();
    } 
    catch(de) 
    {
		//Log it.
    }

```


```javascript

            /** Entity Descriptor Async Sample **/

    var callback = new Callback();
    callback.onSuccess = function(entityDescriptor) {

    }

    new Book().getEntityDescriptorAsync(callback);

```


```javascript

            /** Entity Descriptor Async Transaction Sample **/

    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var entityDescriptorCallback = new Callback();
        entityDescriptorCallback.onSuccess = function() {

        }

        new Book().getEntityDescriptorAsync(entityDescriptorCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = new Lession().getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);


```