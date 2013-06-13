Application Descriptor is the one who connects application to Siminov Framework. It provide basic information about application, which defines the behavior of application.

```xml
				<!-- Design Of ApplicationDescriptor.si.xml -->

<siminov>
    
	<!-- General Application Description Properties -->	
		<!-- Mandatory Field -->
	<property name="name">application_name</property>	
	
		<!-- Optional Field -->
	<property name="description">application_description</property>
	
		<!-- Mandatory Field (Default is 0.0) -->
	<property name="version">application_version</property>



	<!-- Siminov Framework Performance Properties -->	
		<!-- Optional Field (Default is true)-->
	<property name="load_initially">true/false</property>



	<!-- Database Descriptors Used By Application (zero-to-many) -->	
		<!-- Optional Field's -->
	<database-descriptors>
		<database-descriptor>full_path_of_database_descriptor_file</database-descriptor>
	</database-descriptors>
	


	<!-- Event Handlers Implemented By Application (zero-to-many) -->	
		<!-- Optional Field's -->
	<event-handlers>
		<event-handler>full_class_path_of_event_handler_(ISiminovHandler/IDatabaseHandler)</event-handler>
	</event-handlers>

</siminov>

```


```xml
		<!-- Example: ApplicationDescriptor.si.xml Of Siminov ORM Template -->

<siminov>

	<property name="name">SIMINOV TEMPLATE</property>	
	<property name="description">Siminov Template Application</property>
	<property name="version">0.9</property>

	<property name="load_initially">true</property>

	<!-- Database Descriptors -->
	<database-descriptors>
		<database-descriptor>DatabaseDescriptor.si.xml</database-descriptor>
	</database-descriptors>

	
	<!-- Siminov Events -->
	<event-handlers>
	    <event-handler>siminov.orm.template.events.SiminovEventHandler</event-handler>
	    <event-handler>siminov.orm.template.events.DatabaseEventHandler</event-handler>
	</event-handlers>
		
</siminov>


```

> <b>Note</b>: Application Developer can provide their own properties also, and by using following API's they can use properties.
> - Get Properties - getProperties(): It will return all properties associated with Application Descriptor.
> - Get Property - getProperty(Name of Property): It will return property value associated with property name provided.
> - Contains Property - containsProperty(Name of Property): It will return TRUE/FALSE whether property exists or not.
> - Add Property - addProperty(Name of Property, Value of Property ): It will add new property to the  collection of Application Descriptor properties.
> - Remove Property - removeProperty(Name of Property): It will remove property from Application Descriptor properties based on name provided.

## Application Descriptor Elements

###### 1. General Properties About Application

- _**name**_*: Name of application. It is mandatory field. If any resources is created by Siminov Framework then it will be under this folder name.

***

![Application Data Folder Based On Name Defined] (https://raw.github.com/Siminov/android-orm/doc-resources/github-wiki-resources/siminov_template_application_data_folder_structure_for_application_name.png "Application Data Folder Based On Name Defined")

***

- _**descriptor**_: Description of application. It is optional field. 

- _**version**_: Version of application. It is mandatory field. Default is 0.0.

###### 2. Siminov ORM Performance Properties

- _**load_initially**_: TRUE/FALSE: ORM(Object Relational Mapping) to be done at start of application or at the time when its needed. It is optional field. By default its false, means mapping is done when its required.

> <b>Note</b>
> - If load initially is false then application will start quickly.

###### 3. Paths Of Database Descriptor's Used In Application
- Path of all database descriptor's used in application.
- Every database descriptor will have its own database object.

###### 4. Event Handlers Implemented By Application

- Siminov Framework provides two type of event handlers
<p> <b>- ISiminovEvents:</b>
It contains events associated with life cycle of Siminov Framework. such as <b>siminovInitialized</b>, <b>firstTimeSiminovInitialized</b>, <b>siminovStopped</b>.
<p> <b>- IDatabaseEvents:</b>
It contains events associated with database operations. such as <b>databaseCreated</b>, <b>databaseDropped</b>, <b>tableCreated</b>, <b>tableDropped</b>, <b>indexCreated</b>, <b>indexDropped</b>.

- Application can implement these event handlers based on there requirement.

> <b>Note</b>
> - Application descriptor le name should always be same as ApplicationDescriptor.si.xml only.
> - It should always be in root folder of application assests.


## Example: Siminov Template Application - Application Descriptor

![Siminov Template Application] (https://raw.github.com/Siminov/android-orm/doc-resources/github-wiki-resources/siminov_application_template_application_descriptor_path_example.png "Siminov Template Application")