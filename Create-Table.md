## Create Table

Database and its table creation is handled by Core itself. Table structure is defined using entity descriptor file.

Database class also provides API to create table programmatically:


#### Android API: Create Table

```java

    public void createTable() throws DatabaseException;

```

###### Android Sample: Create Table

```java
	
    Book book = new Book();
	
    try {
        book.createTable();
    } catch(DatabaseException databaseException) {
		//Log It
    }

```

#### iOS API: Create Table

```objective-c

    - (void)createTable;

```

###### iOS Sample: Create Table

```objective-c
	
    Book *book = [[Book alloc] init];
	
    @try {
        [book createTable];
    } @catch(SICDatabaseException *databaseException) {
		//Log It
    }

```


#### Windows API: Create Table

```c#

    public void CreateTable();

```

###### Windows Sample: Create Table

```c#
	
    Book book = new Book();
	
    try 
    {
        book.CreateTable();
    } 
    catch(DatabaseException databaseException) 
    {
		//Log It
    }

```




#### JavaScript API: Create Table

```javascript

    - function createTable() {};
    - function createTable(callback, transaction) {};

```

###### JavaScript Sample: Create Table

```javascript
	
    var book = new Book();
	
    try {
        book.createTable();
    } catch(DatabaseException databaseException) {
		//Log It
    }

```

```javascript

    var book = new Book();

```
