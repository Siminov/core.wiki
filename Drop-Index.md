
```java
	public void dropIndex(final String indexName) throws DatabaseException { }
```

<b>Example</b>

```java
	String indexName = "LIQUOR_INDEX_BASED_ON_LINK";
	
	try {
		new Liquor().dropIndex(indexName);
	} catch(DatabaseException databaseException) {
		//Log It.
	}
```
