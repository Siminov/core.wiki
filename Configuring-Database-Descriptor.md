Database Descriptor is the one who defines the schema of database.

```xml
				<!-- Design Of DatabaseDescriptor.si.xml -->

<database-descriptor>

        <!-- General Database Descriptor Properties -->    
	        <!-- Mandatory Field -->
	<property name="database_name">name_of_database_file</property>

	        <!-- Optional Field (Default is sqlite)-->
	<property name="type">type_of_database</property>

	        <!-- Mandatory Field -->
	<property name="version">database_version</property>

		<!-- Optional Field -->
	<property name="description">database_description</property>

		<!-- Optional Field (Default is false) -->
	<property name="is_locking_required">true/false</property>
	
		<!-- Optional Field (Default is false) -->
	<property name="external_storage">true/false</property>

				
	<!-- Database Mapping Descriptor Paths Needed Under This Database Descriptor -->	
	        <!-- Optional Field -->
	<database-mappings>
		<database-mapping path="full_path_of_database_mapping_descriptor_file" />
	</database-mappings>


	<!-- Libraries Needed Under This Database Descriptor -->	
	        <!-- Optional Field -->
	<libraries>
		<library>full_path_of_library_descriptor_file</library>
	</libraries>
	
</database-descriptor>

```

```xml
		<!-- Example: DatabaseDescriptor.si.xml Of Siminov ORM Template -->

<database-descriptor>

	<property name="database_name">SIMINOV-TEMPLATE</property>
	<property name="description">Siminov Template Database Config</property>
	<property name="is_locking_required">true</property>
	<property name="external_storage">false</property>
		
	<database-mappings>
		<database-mapping path="Liquor-Mappings/Liquor.si.xml" />
		<database-mapping path="Liquor-Mappings/LiquorBrand.si.xml" />
	</database-mappings>
	
	<libraries>
		<library>siminov.orm.template.resources</library>
	</libraries>

</database-descriptor>

```

> <b>Note</b>: Application Developer can provide their own properties also, and by using following API's they can use properties.
> - Get Properties - getProperties(): It will return all properties associated with Database Descriptor.
> - Get Property - getProperty(Name of Property): It will return property value associated with property name provided.
> - Contains Property - containsProperty(Name of Property): It will return TRUE/FALSE whether property exists or not.
> - Add Property - addProperty(Name of Property, Value of Property ): It will add new property to the  collection of Database Descriptor properties.
> - Remove Property - removeProperty(Name of Property): It will remove property from Database Descriptor properties based on name provided.

## Database Descriptor Elements

###### 1. General Properties About Database

- _**database_name**_*: Name of database. It is mandatory field. All database files (.db)'s will be placed under the this folder name.

***

![Siminov Template Application Data Folder Structure] (https://raw.github.com/Siminov/android-orm/doc-resources/github-wiki-resources/siminov_template_application_data_folder_structure_for_database_name.png "Siminov Template Application Data Folder Structure")

***

- _**type**_: It defines the type of database. It is optional field. Default is sqlite.

- _**version**_*: Version of database. It is mandatory field. This field is used for database upgradation.

- _**descriptor**_: Description of database. It is optional field.

- _**is_locking_required**_: TRUE/FALSE, Control whether or not the database is made thread-safe by using locks around critical sections.
<p>This is pretty expensive, so if you know that your DB will only be used by a multi threads then you should set this to true.
<p>The default is false. It is optional field.

- _**external_storage**_: It specifies whether database resources needs to be saved on external storage or not (SDCard). It is optional field. Default is false.

###### 2. Paths Of Database Mapping Descriptor Needed Under This Database Descriptor.

> <b>Note</b>
> - Provide full database mapping descriptor file path if you have used XML format to define ORM.
> - Provide full class path of database mapping descriptor POJO class if you have used annotation to define ORM.


###### 3. Paths Of Library Descriptor Needed Under This Database Descriptor.

> <b>Note</b>
> - Provide full package name under which LibraryDescriptor.si.xml file is placed.
> - Siminov framework will automatically read LibraryDescriptor.si.xml file defined under package name provided.


###### 4. Important points about DatabaseDescriptor.si.xml

> <b>Note</b>
> - You can specify any name for DatabaseDescriptor.si.xml file.
> - If any database folder is created, it will be on the name of database defined in DatabaseDescriptor.si.xml file.

## Example: Siminov Template Application - DatabaseDescriptor.si.xml

![Siminov Template Application - DatabaseDescriptor.si.xml] (https://raw.github.com/Siminov/android-orm/doc-resources/github-wiki-resources/siminov_template_application_database_descriptor_path_example.png "Siminov Template Application - DatabaseDescriptor.si.xml")