Database class provides following API's to drop a table.

## 1.

```java
	public void dropTable() throws DatabaseException;
```

<b>Example</b>: Drop Liquor Table Through Liquor Class Object

```java
	try {
		new Liquor().dropTable();
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```
