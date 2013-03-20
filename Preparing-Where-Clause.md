Siminov does not provide any mechanism to prepare where-clause, Providing where clause for fetch API is easy. It take same syntax as we form where-clause for SQLite statement.

## Example: Fetch liquor tuple where liquor type is Beer.

```java
	String whereClause = Liquor.LIQUOR_BRAND + "='" + Liquor.LIQUOR_TYPE_BEER + "'";

	Liquor[] liquors = null;
	try {
		liquors = new Liquor().fetch(whereClause);
	} catch(DatabaseException de) {
		//Log It.
	}
```