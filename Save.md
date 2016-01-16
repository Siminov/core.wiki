## Save

#### Android API: Save

```java

    public final void save() throws DatabaseException;

```

###### Android Sample: Save

```java

    Book c = new Book();
    c.setTitle(Book.TITLE);
    c.setDescription(applicationContext.getString(R.string.c_description));
    c.setAuthor(applicationContext.getString(R.string.c_author));
    c.setLink(applicationContext.getString(R.string.c_link));
  
    try {
        c.save();
    } catch(DatabaseException de) {
		//Log it.
    }

```

#### iOS API: Save

```objective-c

    - (void)save;

```

###### iOS Sample: Save

```objective-c

    Book *c = [[Book alloc] init];
    [c setTitle:[Book BOOK_TYPE_C]];
    [c setDescription:@"c_description"];
    [c setHistory:@"c_author"];
    [c setLink:@"c_link"];
  
    @try {
        [c save];
    } @catch(SICDatabaseException *databaseException) {
		//Log it.
    }

```


#### Windows API: Save

```c#

    public void Save();

```

###### Windows Sample: Save

```c#

    Book c = new Book();
    c.SetTitle(Book.BOOK_TYPE_C);
    c.SetDescription("c_description");
    c.SetAuthor("c_author");
    c.SetLink("c_link");
  
    try 
    {
        c.Save();
    } 
    catch(DatabaseException de) 
    {
		//Log it.
    }

```



#### JavaScript API: Save

```javascript

    - this.save = function() {};
    - this.saveAsync = function(callback, transaction) {};

```

###### JavaScript Sample: Save

```javascript

            /** Save Sample **/

    var c = new Book();
    c.setTitle(Book.BOOK_TYPE_C);
    c.setDescription("c_description");
    c.setHistory("c_author");
    c.setLink("c_link");
  
    try {
        c.save();
    } 
    catch(DatabaseException de) {
		//Log it.
    }

```

```javascript

            /** Save Async Sample **/

    var c = new Book();
    c.setTitle(Book.BOOK_TYPE_C);
    c.setDescription("c_description");
    c.setHistory("c_author");
    c.setLink("c_link");
  
    var callback = new Callback();
    callback.onSuccess = function() {

    }

    c.saveAsync(callback);

```

```javascript

            /** Save Async Transaction Sample **/

    var c = new Book();
    c.setTitle(Book.BOOK_TYPE_C);
    c.setDescription("c_description");
    c.setHistory("c_author");
    c.setLink("c_link");
  
    var callback = new Callback();
    callback.onExecute = function(transaction) {

        var saveCallback = new Callback;
        saveCallback.onSuccess = function() {
        }

        c.saveAsync(saveCallback, transaction);
    }

    callback.onSuccess = function() {

    }

    var databaseDescriptor = c.getDatabaseDescriptor();
    Database.beginTransactionAsync(databaseDescriptor, callback);

```