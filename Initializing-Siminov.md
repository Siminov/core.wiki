Every application when it starts they need to first initialize Siminov. They can do this by invoking initialize method of <i>siminov.orm.Siminov</i> class by passing <b>Application-Context</b> object as parameter to method.


There are two ways to initialize siminov.

- - _**Initializing Siminov By Extending Application Class**_

```
public class ApplicationSiminov extends Application {

	public void onCreate() { 
		super.onCreate();

		initializeSiminov();
	}
	
	private void initializeSiminov() {
		siminov.orm.Siminov.initialize(this);
	}
}
```

> <b>Note</b>
> - Android provides support in every application to create an application wide class. The base class for this is the <i>android.app.Application<i/> class.


- - _**Initializing Siminov By Extending Activity Class**_

```
public class HomeActivity extends Activity {
	
	public void onCreate(Bundle savedInstanceState) {
		initializeSiminov();
	}

	private void initializeSiminov() {
		siminov.orm.Siminov.initialize(getApplicationContext());
	}
}
```

> <b>Note</b>
> - If you are initializing siminov from activity sub class then you should pass application context not the activity context. See above example.

- - _**Important points about Initializing Siminov**_

> <b>Note</b>
> - Application should call <i>siminov.orm.Siminov</i> initialize only once in the life time of application.
> - Once siminov initialize it can not be re initialized.

