```java
	public final Iterator<String> getMandatoryFields() throws DatabaseException;
```

## Example: Get All Column Names Which Are Marked As Manadatory Fields.

```java
	Iterator<String> mandatoryFields = null;
	try {
		mandatoryFields = new Liquor().getMandatoryFields();
	} catch(DatabaseException de) {
		//Log it.
	}
```