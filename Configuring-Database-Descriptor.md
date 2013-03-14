Database Descriptor is the one who defines the schema of database.

```xml
				<!-- Design Of DatabaseDescriptor.si.xml -->

<database-descriptor>

    <!-- General Database Descriptor Properties -->    
	    <!-- Mandatory Field -->
	<property name="database_name">name_of_database_file</property>
	
		<!-- Optional Field -->
	<property name="description">database_description</property>

		<!-- Optional Field (Default is false) -->
	<property name="is_locking_required">true/false</property>
	
		<!-- Optional Field -->
	<property name="database_implementer">full_class_name_of_database_implementor</property>
	
		<!-- Optional Field -->
	<property name="password">password_of_database</property>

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
		<!-- Example: DatabaseDescriptor.si.xml Of Siminov ORM Tempalte -->

<database-descriptor>

	<property name="database_name">SIMINOV-TEMPLATE</property>
	<property name="description">Siminov Template Database Config</property>
	<property name="is_locking_required">true</property>
	<property name="external_storage">false</property>
	<property name="database_implementer"></property>
	<property name="password"></property>
		
	<database-mappings>
		<database-mapping path="Liquor-Mappings/Liquor.si.xml" />
		<database-mapping path="Liquor-Mappings/LiquorBrand.si.xml" />
	</database-mappings>
	
	<libraries>
		<library>siminov.orm.template.resources</library>
	</libraries>

</database-descriptor>

```

## Database Descriptor Elements

###### 1. General Properties About Database

- _**database_name**_*: Name of database. It is mandatory field. All database files (.db)'s will be placed under the this folder name.

***

![Siminov Template Application Data Folder Structure] (https://raw.github.com/Siminov/andiormdocres/master/document-resources/siminov_template_application_data_folder_structure_for_database_name.png "Siminov Template Application Data Folder Structure")

***

- _**descriptor**_: Description of database. It is optional field.

- _**is_locking_required**_: TRUE/FALSE, Control whether or not the database is made thread-safe by using locks around critical sections.
<p>This is pretty expensive, so if you know that your DB will only be used by a multi threads then you should set this to true.
<p>The default is false. It is optional field.

- _**database_implementer**_: Full name of a class which provides implementation for IDatabase interfaces. It is optional field. Default siminov framework handles this.

- _**password**_: Used for security purpose. It is optional field.
> <b>Note</b>
> <p>Siminov does not provide any security for database. If you want your database data needs to encrypted,
then you can include SQLCipher implementation provided by siminov framework in your application. For more detail see SQLCipher Encryption section of this developer guide.

- _**external_storage**_: It specifies whether database resources needs to be saved on external storage or not (SDCard). It is optional field. Default is false.


###### 2. Paths Of Database Mapping Descriptor Needed Under This Database Descriptor.

> <b>Note</b>
> - Provide full database mapping descriptor file path if you have used XML format to define ORM.
> - Provide full class path of database mapping descriptor POJO class if you have used annotation to define ORM.


###### 3. Paths Of Library Descriptor Needed Under This Database Descriptor.

> <b>Note</b>
> - Provide full package name under which LibraryDescriptor.si.xml file is placed.
> - Siminov framework will automatically read LibraryDescriptor.si.xml file defined under package name provided.


###### 3. Important points about DatabaseDescriptor.si.xml

> <b>Note</b>
> - You can specify any name for DatabaseDescriptor.si.xml file.
> - If any database folder is created, it will be on the name of database defined in DatabaseDescriptor.si.xml file.

## Example: Siminov Template Application - DatabaseDescriptor.si.xml

![Siminov Template Application - DatabaseDescriptor.si.xml] (https://raw.github.com/Siminov/andiormdocres/master/document-resources/siminov_template_application_database_descriptor_path_example.png "Siminov Template Application - DatabaseDescriptor.si.xml")
