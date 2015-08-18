## Create Index

Define index structure using EntityDescriptor.si.xml file

#### Android Sample: DatabaseDescriptor.si.xml 
  
```xml

    <entity-descriptor>

        <indexes>

            <index>
                <property name="name">LIQUOR_INDEX_BASED_ON_LINK</property>
                <property name="unique">true</property>
                <property name="column">HISTORY</property>
            </index>
									
        </indexes>

    </entity-descriptor>			

```

#### iOS Sample: DatabaseDescriptor.si.xml

```xml

    <entity-descriptor>

        <indexes table_name="LIQUOR" class_name="Liquor">

            <index>
                <property name="name">LIQUOR_INDEX_BASED_ON_LINK</property>
                <property name="unique">true</property>
                <property name="column">HISTORY</property>
            </index>
									
        </indexes>

    </entity-descriptor>			

```

#### Windows Sample: DatabaseDescriptor.si.xml

```xml

    <entity-descriptor>

        <indexes table_name="LIQUOR" class_name="Siminov.Core.Sample.Model.Liquor">

            <index>
                <property name="name">LIQUOR_INDEX_BASED_ON_LINK</property>
                <property name="unique">true</property>
                <property name="column">HISTORY</property>
            </index>
									
        </indexes>

    </entity-descriptor>			

```


