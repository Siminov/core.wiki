It provides util classes which provides additional benefits.

## 1. siminov.orm.utils.Utils

```java

/**
 * Exposes utility methods which can be used by both SIMINOV/Application. 
 */
public class Utils {

	/**
	 * Get string from input stream.
	 * @param inputStream Input Stream.
	 * @return String
	 * @throws SiminovException If any exception occur while getting string from input stream.
	 */
	public static String toString(final InputStream inputStream) throws SiminovException;
	
	
	/**
	 * Get input stream from string.
	 * @param string String.
	 * @return Input Stream.
	 * @throws SiminovException If any exception occur while getting input stream from string.
	 */
	public static InputStream toInputStream(final String string) throws SiminovException;
	
	
	/**
	 * Get input stream from string.
	 * @param bytes Byte Array.
	 * @return Input Stream.
	 * @throws SiminovException If any exception occur while getting input stream from byte array.
	 */
	public static InputStream toInputStream(final byte[] bytes) throws SiminovException;
	
	
	/**
	 * Get generated unique id.
	 * @return Long Unique Id.
	 */
	public static Long generateUniqueId();
	
	
	/**
	 * Check whether application is running on emulator or not.
	 * @return TRUE: If application is running on emulator, FALSE: If application is not running on emulator.
	 */
	public static boolean isEmulator();
}

```