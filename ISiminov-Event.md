<b>ISiminov</b> is a event handler which automatically gets triggered when action happen in framework. Application have to provide implementation for <i>ISiminov</i> event notifier and register them with siminov.

```java
public interface ISiminovEvents {

	public void onFirstTimeSiminovInitialized();

	public void onSiminovInitialized();

	public void onSiminovStopped();
}
```

###### 1. On First Time Siminov Initialized - onFirstTimSiminovInitialized()
It is triggered when siminov is initialized for first time. In this you can perform tasks which are related to initialization of things only first time of application starts.

- Example: Preparing initial data for application, which is required by application in its life
time, Since it is to be done only once, therefore we will use <i>onFirstTimeSiminovInitialized</i> API.

```java
public void onFirstTimeSiminovInitialized() {
	new DatabaseUtils().prepareData();
}
```

> <b>Note</b>
> - This API will be triggered only once when siminov is initialized first time.


###### 2. On Siminov Initialized - onSiminovInitialized()
It is triggered whenever siminov is initialized.

> <b>Note</b>
> - This doesn't gets triggered when siminov is first time initialized, instead of this <i>onFirstTimeSiminovInitialized</i> API will be triggered.


###### 3. On Siminov Stopped - onSiminovStopped()
It is triggered when siminov is shutdown.

## Example: Siminov Sample Application - ISiminov Event Handler

![Example: Siminov Sample Application - ISiminov Event Handler] (https://raw.github.com/Siminov/android-core/doc-resources/github-wiki-resources/isiminov_core_application_sample_example.png "Example: Siminov Core Sample Application - ISiminov Event Handler")