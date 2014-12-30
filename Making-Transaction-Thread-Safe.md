By default any transaction executed on database is not thread safe, android provides API to make all transaction thread-safe by using locks around critical sections. This is pretty expensive, so if you know that your DB will only be used by a single thread then you should not use this in your application.

<b>Android API</b>: setTransactionSafe Enable/Disable

```java
	public void setTransactionSafe(boolean isTransactionSafe);
```

Configuring transaction thread-safe in siminov. To enable/disable transaction thread-safe in siminov you have to use property is locking required defined in DatabaseDescriptor.si.xml file.

***

![Siminov Sample Application - IS Locking Enable] (https://raw.github.com/Siminov/android-core/doc-resources/github-wiki-resources/siminov_core_sample_application_transaction_safe_example.png "Siminov Core Sample Application - IS Locking Enable")

***