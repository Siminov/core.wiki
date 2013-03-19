<b>ISiminov</b> provides framework based event handling which automatically gets triggered based on particular action. Application have to provide implementation for <i>ISiminov</i> event notifier and register them with siminov.

```
public interface ISiminovEvents {

	public void firstTimeSiminovInitialized();

	public void siminovInitialized();

	public void siminovStopped();
}
```

###### 1. First Time Siminov Initialized - firstTimSiminovInitialized()
It is triggered when siminov is initialized for first time. In this you can perform tasks which are related to initialization of things only first time of application starts.

- Example: Preparing initial data for application, which is required by application in its life
time, Since it is to be done only once, therefore we will use <i>firstTimeSiminovInitialized</i> API.

```
public void firstTimeSiminovInitialized() {
	new DatabaseUtils().prepareData();
}
```

> <b>Note</b>
> - This API will be triggered only once when siminov is initialized first time.


###### 2. Siminov Initialized - siminovInitialized()
It is triggered whenever siminov is initialized.

> <b>Note</b>
> - This doesn't gets triggered when siminov is first time initialized, instead of this <i>firstTimeSiminovInitialized</i> API will be triggered.


###### 3. Siminov Stopped - siminovStopped()
It is triggered when siminov is shutdown.

## Example: Siminov Template Application - ISiminov Event Handler

![Example: Siminov Template Application - ISiminov Event Handler] (https://raw.github.com/Siminov/andiormdocres/master/document-resources/isiminov_application_template_example.png "Example: Siminov Template Application - ISiminov Event Handler")

