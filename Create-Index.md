## Define index structure using DatabaseMappingDescriptor.si.xml file

```xml
<database-mapping-descriptor>

	<entity table_name="LIQUOR" class_name="siminov.orm.template.model.Liquor">

		<index name="LIQUOR_INDEX_BASED_ON_LINK" unique="true">
			<column>HISTORY</column>
		</index>
									
	</entity>

</database-mapping-descriptor>			
```
