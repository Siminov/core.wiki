Database Mapping Descriptor is one which does ORM, it maps POJO class to database table.

```xml
				<!-- Design Of DatabaseMappingDescriptor.si.xml -->

<database-mapping>

    <!-- General Properties Of Table And Class -->
    
	    <!-- TABLE_NAME: Mandatory Field -->
	    <!-- CLASS_NAME: Mandatory Field -->
	<table table_name="name_of_table" class_name="mapped_pojo_class_name">
		
	    <!-- Column Properties Required Under This Table -->
	    
		<!-- Optional Field -->
		
			<!-- VARIABLE_NAME: Mandatory Field -->
			<!-- COLUMN_NAME: Mandatory Field -->
		<column variable_name="class_variable_name" column_name="column_name_of_table">
		    
			    <!-- Mandatory Field -->
			<property name="type">int/java.lang.Integer/long/java.lang.Long/float/java.lang.Float/boolean/java.lang.Boolean/char/java.lang.Character/java.lang.String/void/java.lang.Void/short/java.lang.Short</property>
			
				<!-- Optional Field (Default is false) -->
			<property name="primary_key">true/false</property>
			
				<!-- Optional Field (Default is false) -->
			<property name="not_null">true/false</property>
			
				<!-- Optional Field (Default is false) -->
			<property name="unique">true/false</property>
			
				<!-- Optional Field -->
			<property name="check">condition_to_be_checked (Eg: variable_name 'condition' value; variable_name > 0)</property>
			
				<!-- Optional Field -->
			<property name="default">default_value_of_column (Eg: 0.1)</property>
		
		</column>		

		
		
		<!-- Index Properties -->
				
		<!-- Optional Field -->
			<!-- NAME: Mandatory Field -->
			<!-- UNIQUE: Optional Field (Default is false) -->
		<index name="name_of_index" unique="true/false">
			<column>column_name_needs_to_add</column>
		</index>
		
		
		
		<!-- Map Relationship Properties -->
				
		<!-- Optional Field -->	
		<relationships>
		    
			    <!-- REFER: Mandatory Field -->
			    <!-- REFER_TO: Mandatory Field -->
			<one-to-one refer="class_variable_name" refer_to="map_to_pojo_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
					
					<!-- Optional Field (Default is false) -->
				<property name="load">true/false</property>
			</one-to-one>		
			
			    <!-- REFER: Mandatory Field -->
			    <!-- REFER_TO: Mandatory Field -->
			<one-to-many refer="class_variable_name" refer_to="map_to_pojo_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
					
					<!-- Optional Field (Default is false) -->
				<property name="load">true/false</property>
			</one-to-many>		

		            <!-- REFER: Mandatory Field -->
			    <!-- REFER_TO: Mandatory Field -->
			<many-to-one refer="class_variable_name" refer_to="map_to_pojo_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
					
					<!-- Optional Field (Default is false) -->
				<property name="load">true/false</property>
			</many-to-one>		

			    <!-- REFER: Mandatory Field -->
			    <!-- REFER_TO: Mandatory Field -->
			<many-to-many refer="class_variable_name" refer_to="map_to_pojo_class_name" on_update="cascade/restrict/no_action/set_null/set_default" on_delete="cascade/restrict/no_action/set_null/set_default">
					
					<!-- Optional Field (Default is false) -->
				<property name="load">true/false</property>
			</many-to-many>		
									
		</relationships>

	</table>

</database-mapping>


```


```xml
		<!-- Example: DatabaseMappingDescriptor.si.xml Of Siminov ORM Template -->

<database-mapping>

	<table table_name="LIQUOR" class_name="siminov.orm.template.model.Liquor">
		
		<column variable_name="liquorType" column_name="LIQUOR_TYPE">
			<property name="type">TEXT</property>
			<property name="primary_key">true</property>
			<property name="not_null">true</property>
			<property name="unique">true</property>
		</column>		

		<column variable_name="description" column_name="DESCRIPTION">
			<property name="type">TEXT</property>
		</column>

		<column variable_name="history" column_name="HISTORY">
			<property name="type">TEXT</property>
		</column>

		<column variable_name="link" column_name="LINK">
			<property name="type">TEXT</property>
			<property name="default">www.wikipedia.org</property>
		</column>

		<column variable_name="alcholContent" column_name="ALCHOL_CONTENT">
			<property name="type">TEXT</property>
		</column>

		<index name="LIQUOR_INDEX_BASED_ON_LINK" unique="true">
			<column>HISTORY</column>
		</index>

		<relationships>

		    <one-to-many refer="liquorBrands" refer_to="siminov.orm.template.model.LiquorBrand" on_update="cascade" on_delete="cascade">
				<property name="load">true</property>
		    </one-to-many>		
		    
		</relationships>
											
	</table>

</database-mapping>		

```

## Database Mapping Descriptor Elements

###### 1. Table Tag
It map database table to its corresponding POJO class.

- _**table_name**_*: Name of table. It is mandatory field.
- _**class name**_*: Name of POJO class name which is to be mapped to table name. It is mandatory field.

###### 2. Column Tag
It map database table column to its corresponding variable of POJO class.

- _**column_name**_*: Name of column. It is mandatory field.
- _**variable_name**_*: Name of variable. It is mandatory field.

<p><b>Properties Of Column Tag</b>
- _**type**_*: Java variable type (<i>int, java.lang.Integer, long, java.lang.Long, 
float, java.lang.Float, boolean, java.lang.Boolean, char, java.lang.Character, java.lang.String,
byte, java.lang.Byte, void, java.lang.Void, short, java.lang.Short</i>). It is mandatory property.

For more details see Data Type section of this developer guide.

- _**primary_key**_*: <b>TRUE/FALSE</b>. It defines whether the column is primary key of table or not. It is optional property. Default value is false.

- _**not_null**_*: <b>TRUE/FALSE</b>. It defines whether the column value can be empty or not. It is optional property. Default value is false.

- _**unique**_*: <b>TRUE/FALSE</b>. It defines whether the column value should be unique or not. It is optional property. Default value is false.

- _**default**_: It defines the default value of column. It is optional property.

- _**check**_: It is used to put condition on column value. It is optional property.


> <b>Note</b>: Application Developer can provide their own properties also, and by using following API's they can use properties.
> - Get Properties - getProperties(): It will return all properties associated with Database Mapping Descriptor Column.
> - Get Property - getProperty(Name of Property): It will return property value associated with property name provided.
> - Contains Property - containsProperty(Name of Property): It will return TRUE/FALSE whether property exists or not.
> - Add Property - addProperty(Name of Property, Value of Property ): It will add new property to the  collection of Database Mapping Descriptor Column properties.
> - Remove Property - removeProperty(Name of Property): It will remove property from Database Mapping Descriptor Column properties based on name provided.

###### 3. Index Tag
It defines the structure of index needed on the table.

- _**name**_*: Name of the index. It is mandatory field.

- _**unique**_: <i>TRUE/FALSE</i>. It defines whether index needs to be unique or not. It is not mandatory property. Default value is false.

(A unique index guarantees that the index key contains no duplicate values and therefore every row in the table is in some way unique).

<p><b>Index Column Tag</b>
- _**column**_*: Name of columns included in index. Atleast one column should be included.

###### 4. Relationship Tag
It defines relationship between object. Relationship can be of four types:

- _**One To One Relationship (one-to-one)**_: In a one-to-one relationship, each row in one database table is linked to one and only one other row in another table.

- _**One To Many Relationship (one-to-many)**_: In a one-to-many relationship, each row in the related to table can be related to many rows in the relating table. This effectively save storage as the related
record does not need to be stored multiple times in the relating table.

- _**Many To One Relationship (many-to-one)**_: In a many-to-one relationship one entity (typically a column or set of columns) contains values that refer to another entity (a column or set of columns) that has unique values.

- _**Many To Many Relationship (many-to-many)**_: In a many-to-many relationship, one or more rows in a table can be related to 0, 1 or many rows in another table. A mapping table is required in order to implement such a relationship.


<p><b>Relationship Attributes</b>

- _**refer**_*: Name of variable which needs to be mapped. It is mandatory field.

- _**refer_to**_*: Class name of mapped variable. It is mandatory field.

- _**on_update**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when update occur.

- _**on_delete**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when delete occur.


<p><b>Relationship Properties</b>

- _**load**_*: It defines whether it need to be load or not.

> <b>Note</b>
> - Application developer can assign any name to DatabaseMappingDescriptor.si.xml file.
> - It descriptor le should be in same place as per defined in DatabaseDescriptor.si.xml file.


## Example: Siminov Template Application - Database Mapping Descriptor

![Siminov Template Application] (https://raw.github.com/Siminov/android-orm/doc-resources/github-wiki-resources/siminov_template_database_descriptor_mapping_path_example.png "Siminov Template Application")