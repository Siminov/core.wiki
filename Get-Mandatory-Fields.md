## Get Mandatory Fields

#### Android API: Get Mandatory Fields

```java

    public final Iterator<String> getMandatoryFields() throws DatabaseException;

```

- _Android Sample: Get Column Names_

```java

    Iterator<String> mandatoryFields = null;
    try {
        mandatoryFields = new Book().getMandatoryFields();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Get Mandatory Fields

```objective-c

    - (NSArray *)getMandatoryFields;

```

- _iOS Sample: Get Column Names_

```objective-c

    NSArray *mandatoryFields = nil;
    @try {
        mandatoryFields = [[[Book alloc] init] getMandatoryFields];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```

#### Windows API: Get Mandatory Fields

```c#

    public IEnumerator<String> GetMandatoryFields();

```

- _Windows Sample: Get Column Names_

```c#

    IEnumerator<String> mandatoryFields = null;
    try 
    {
        mandatoryFields = new Book().GetMandatoryFields();
    } 
    catch(DatabaseException de) 
    {
		//Log it.
    }

```



#### JavaScript API: Get Mandatory Fields

```javascript

    - this.getMandatoryFields = function();
    - this.getMandatoryFieldsAsync = function(callback, transaction);

```

- _JavaScript Sample: Get Column Names_

```javascript

            /** Get Mandatory Fields Sample **/
   
    var mandatoryFields = null;
    try {
        mandatoryFields = new Book().getMandatoryFields();
    } catch(DatabaseException de) {
		//Log it.
    }

```


```javascript

            /** Get Mandatory Fields Async Sample **/

    var callback = new Callback();
    callback.onSuccess = function(mandatoryFields) {

    }

    new Book().getMandatoryFieldsAsync(callback);

```


```javascript

            /** Get Mandatory Fields Async Transaction API **/
 
    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var mandatoryFieldsCallback = new Callback();
        mandatoryFieldsCallback.onSuccess = function() {

        }

        new Book().getMandatoryFieldsAsync(mandatoryFieldsCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = new Lession().getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);


```