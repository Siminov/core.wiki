This is general exception, which is thrown through Siminov database API's, if any exception occur which doing any database operations.

```java
public class DatabaseException extends RuntimeException {

	public String getClassName() { }
	public void setClassName(String className) { }

	public String getMethodName() { }
        public void setMethodName(String methodName) { }

	public String getMessage() { }
	public void setMessage(String message) { }
 
}
```