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
                                            Example: Siminov Template Application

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



