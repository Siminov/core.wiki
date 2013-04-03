<b>IDataTypeHandler Interface</b>: Exposes convert API which is responsible to provide column data type based on java variable data type.

```java

public interface IDataTypeHandler {

	public String convert(String dataType);
	
}

```

## 1. Convert Data Type - convert(Data Type)
Converts java variable data type to database column data type.
 