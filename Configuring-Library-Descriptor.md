Library Descriptor is the one who defines the properties of library.

```xml
				<!-- Design Of LibraryDescriptor.si.xml -->

<library-descriptor>

    <!-- General Properties Of Library -->
    
    <!-- Mandatory Field -->
	<property name="name">name_of_library</property>
	
	<!-- Optional Field -->
	<property name="description">description_of_library</property>

	
	
	<!-- Database Mappings Needed Under This Library Descriptor -->
	
	<!-- Optional Field -->
		<!-- Database Mapping Descriptors -->
	<database-mapping-descriptors>
		<database-mapping-descriptor>name_of_database_descriptor.full_path_of_database_mapping_descriptor_file</database-mapping-descriptor>
	</database-mapping-descriptors>
	 
</library-descriptor>

```


```xml
		<!-- Example: LibraryDescriptor.si.xml Of Siminov ORM Template -->

<library-descriptor>

	<property name="name">SIMINOV ORM LIBRARY TEMPLATE</property>
	<property name="description">Siminov ORM Library Template</property>

	<database-mapping-descriptors>
		<database-mapping-descriptor>SIMINOV-ORM-TEMPLATE.Credential.si.xml</database-mapping-descriptor>
	</database-mapping-descriptors>
	 
</library-descriptor>


```

> <b>Note</b>: Application Developer can provide their own properties also, and by using following API's they can use properties.
> - Get Properties - getProperties(): It will return all properties associated with Library Descriptor.
> - Get Property - getProperty(Name of Property): It will return property value associated with property name provided.
> - Contains Property - containsProperty(Name of Property): It will return TRUE/FALSE whether property exists or not.
> - Add Property - addProperty(Name of Property, Value of Property ): It will add new property to the  collection of Library Descriptor properties.
> - Remove Property - removeProperty(Name of Property): It will remove property from Library Descriptor properties based on name provided.


## Library Descriptor Elements

###### 1. General properties about library descriptor

- _**name**_*: Name of library. It is mandatory field.

- _**descriptor**_: Description of library. It is optional field.

###### 2. Database mapping descriptor paths needed under this database descriptor.

> <b>Note</b>
> - Provide full database mapping descriptor file path if you have used xml format to define ORM.
> - Provide full class path of database mapping descriptor POJO class if you have used annotation to define ORM.

###### 3. Important points about library descriptor
> <b>Note</b>
> - Library descriptor file name should be same as LibraryDescriptor.si.xml.
> - It should always be in root package specified in DatabaseDescriptor.si.xml file.

## Example: Siminov Template Application - Library Descriptor

![Siminov Template Application] (https://raw.github.com/Siminov/android-orm/doc-resources/github-wiki-resources/siminov_library_template_path_example.png "Siminov Template Application")