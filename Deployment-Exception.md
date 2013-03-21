This is run-time exception, which is thrown if any exception occur at time of initialization of Siminov.

```java
	public class DeploymentException extends RuntimeException {

		public String getClassName() { }

		public void setClassName(String className) { }

		public String getMethodName() { }
		
		public void setMethodName(String methodName) { }

		public String getMessage() { }

		public void setMessage(String message) { }
 

	}
```