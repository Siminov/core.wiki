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
		<event-handler>full_class_path_of_event_handler_(ICoreHandler/IDatabaseHandler)</event-handler>
	</event-handlers>

</siminov>

```


```xml

		<!-- Example: ApplicationDescriptor.si.xml Of Siminov ORM Tempalte -->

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


## Application Descriptor Elements

###### 1. General Properties About Application

- _**name**_*: Name of application. It is mandatory field. If any resources is created by Siminov Framework then it will be under this folder name.

***

![Application Data Folder Based On Name Defined] (https://raw.github.com/Siminov/andi/master/SIMINOV-ORM/doclet.assets/documentation-resources/siminov_template_application_data_folder_structure_for_application_name.png?login=pranavchauhan01&token=2bc6542d329d4e964f485c8dc37d207e "Application Data Folder Based On Name Defined")

***

- _**descriptor**_: Description of application. It is optional field. 

- _**descriptor**_: Version of application. It is mandatory field. Default is 0.0.