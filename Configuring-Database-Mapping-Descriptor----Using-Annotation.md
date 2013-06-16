Annotation is another way to do ORM, it maps POJO class to database table.
(Annotations provide data about a program that is not part of the program itself. They
have no direct eect on the operation of the code they annotate)

```java

@Table(tableName="name_of_table")
@Indexes({
	@Index(name="name_of_index", unique="true/false", value={
		@IndexColumn(column="column_name_needs_to_add")
	}), 
})
public class DatabaseMappingDescriptor {

	@Column(columnName="column_name_of_table",
			properties={
				@Property(name="primary_key", value="true/false"),
				@Property(name="not_null", value="true/false"), 
				@Property(name="unique", value="true/false")
				@Property(name="check", value="condition_to_be_checked (Eg: variable_name 'condition' value; variable_name > 0)")
				@Property(name="default", value="default_value_of_column (Eg: 0.1)")
				})
	@OneToOne(onUpdate="cascade/restrict/no_action/set_null/set_default", onDelete="cascade/restrict/no_action/set_null/set_default", 
	properties={
		@RelationshipProperty(name=RelationshipProperty.LOAD, value="true")
		})
	@OneToMany(onUpdate="cascade/restrict/no_action/set_null/set_default", onDelete="cascade/restrict/no_action/set_null/set_default", 
	properties={
		@RelationshipProperty(name=RelationshipProperty.LOAD, value="true")
		})
	@ManyToOne(onUpdate="cascade/restrict/no_action/set_null/set_default", onDelete="cascade/restrict/no_action/set_null/set_default", 
	properties={
		@RelationshipProperty(name=RelationshipProperty.LOAD, value="true")
		})
	@ManyToMany(onUpdate="cascade/restrict/no_action/set_null/set_default", onDelete="cascade/restrict/no_action/set_null/set_default", 
	properties={
		@RelationshipProperty(name=RelationshipProperty.LOAD, value="true")
		})
	private String variableName = null;
	
}

```


```java
                                            Example: Siminov Hybrid Template Application

@Table(tableName=Liquor.TABLE_NAME)
@Indexes({
	@Index(name="LIQUOR_INDEX_BASED_ON_LINK", unique=true, value={
		@IndexColumn(column=Liquor.LINK)
	}), 
})
public class Liquor extends Database implements Serializable {
	
	@Column(columnName=LIQUOR_TYPE,
			properties={
				@Property(name=Property.PRIMARY_KEY, value="true"),
				@Property(name=Property.NOT_NULL, value="true"), 
				@Property(name=Property.UNIQUE, value="true")
				})
	private String liquorType = null;
	
	@Column(columnName=DESCRIPTION)
	private String description = null;
	
	@Column(columnName=HISTORY)
	private String history = null;

	@Column(columnName=LINK,
			properties={
				@Property(name=Property.DEFAULT, value="www.wikipedia.org")
				})
	private String link = null;
	
	@Column(columnName=ALCHOL_CONTENT)
	private String alcholContent = null;

	@OneToMany(onUpdate="cascade", onDelete="cascade", 
			properties={
				@RelationshipProperty(name=RelationshipProperty.LOAD, value="true")
		})
	private ArrayList<LiquorBrand> liquorBrands = null;

}
```

## Annotation Tags

###### 1. @Table: It map database table to its corresponding POJO class.
- _**tableName**_*: Name of table. It is mandatory field.

###### 2. @Indexes: It contain all index required on table.

###### 3. @Index: It defines the structure of index needed on the table.

- _**name**_*: Name of the index. It is mandatory field.

- _**unique**_*: <i>TRUE/FALSE</i>. It defines whether index needs to be unique or not. It is not mandatory property. Default value is false. (A unique index guarantees that the index key contains no duplicate values and therefore every row in the table is in some way unique).
<p><b>Index Column Tag</b>
- _**column**_*: Name of columns included in index. At-least one column should be included.

###### 4. @Column: It map database table column to its corresponding variable of POJO class.
- _**columnName**_*: Name of column. It is mandatory field.
<p><b>Properties Of Column</b>: @Properties: It contain all properties needed by column.
<p><b>Properties Of Column Tag</b>: @Property: This tag defines a particular property of column.

- _**primary_key - ColumnProperty.PRIMARY_KEY**_: <i>TRUE/FALSE</i>. It defines whether the column is primary key of table or not. It is optional property. Default value is false.

- _**not_null - ColumnProperty.NOT_NULL**_*: <i>TRUE/FALSE</i>. It defines whether the column value can be empty or not. It is optional property. Default value is false.

- _**unique - ColumnProperty.UNIQUE**_*: <i>TRUE/FALSE</i>. It defines whether the column value should be unique or not. It is optional property. Default value is false.

- _**default - ColumnProperty.DEFAULT**_*: It define the default value of column. It is optional property.

- _**check - ColumnProperty.CHECK**_*: It is used to put condition on column value. It is optional property.


###### 5. @OneToOne: This tag defines one-to-one relationship, where each row in one database table is linked to 1 and only 1 other row in another table.

- _**onUpdate**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when update occur.

- _**onDelete**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when delete occur.

###### 5. @OneToMany: This tag defines one-to-many relationship, where each row in the related to table can be related to many rows in the relating table. This effectively save storage as the related record does not need to be stored multiple times in the relating table.

- _**onUpdate**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when update occur.

- _**onDelete**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when delete occur.


###### 5. @ManyToOne: This tag defines one-to-many relationship, where one entity (typically a column or set of columns) contains values that refer to another entity. (a column or set of columns) that has unique values.

- _**onUpdate**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when update occur.

- _**onDelete**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when delete occur.

###### 5. @ManyToMany: This tag defines one-to-many relationship, where one or more rows in a table can be related to 0, 1 or many rows in another table. A mapping table is required in order to implement such a relationship.

- _**onUpdate**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when update occur.

- _**onDelete**_*: <i>cascade/restrict/no action/set null/set_default</b>. It defines action needs to be done, when delete occur.

<b>Relationship Property Tag: @RelationshipProperty</b>
- _**load**_: <i>TRUE/FALSE</i>, It defines whether it need to be load or not.


