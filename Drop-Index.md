## Drop Index

#### Android API: Drop Index

```java

    public void dropIndex(final String indexName) throws DatabaseException { }

```

###### Android Sample: Drop Index

```java

    String indexName = "BOOK_INDEX_BASED_ON_AUTHOR";
	
    try {
        new Book().dropIndex(indexName);
    } catch(DatabaseException databaseException) {
		//Log It.
    }

```

#### iOS API: Drop Table

```objective-c

    - (void)dropIndex:(NSString *)indexName;

```

###### iOS Sample: Drop Table

```objective-c

    NSString *indexName = @"BOOK_INDEX_BASED_ON_AUTHOR";
	
    @try {
        [[[Book alloc] init] dropIndex:indexName];
    } @catch(SICDatabaseException *databaseException) {
		//Log It.
    }

```

#### Windows API: Drop Index

```c#

    public void DropIndex(String indexName) { }

```

###### Windows Sample: Drop Index

```c#

    String indexName = "BOOK_INDEX_BASED_ON_AUTHOR";
	
    try 
    {
        new Book().DropIndex(indexName);
    } 
    catch(DatabaseException databaseException) 
    {
		//Log It.
    }
```



#### JavaScript API: Drop Index

```c#

    this.dropIndex = function(indexName) { }

```

###### JavaScript Sample: Drop Index

```c#

    var indexName = "BOOK_INDEX_BASED_ON_AUTHOR";
	
    try {
        new Book().dropIndex(indexName);
    } catch(databaseException) {
		//Log It.
    }

```