## Create Index

Define index structure using EntityDescriptor.si.xml file

#### Android Sample: DatabaseDescriptor.si.xml 
  
```xml

    <entity-descriptor>

        <indexes>

            <index>
                <property name="name">BOOK_INDEX_BASED_ON_AUTHOR</property>
                <property name="unique">true</property>
                <property name="column">AUTHOR</property>
            </index>
									
        </indexes>

    </entity-descriptor>			

```

#### iOS Sample: DatabaseDescriptor.si.xml

```xml

    <entity-descriptor>

        <indexes table_name="BOOK" class_name="Book">

            <index>
                <property name="name">BOOK_INDEX_BASED_ON_AUTHOR</property>
                <property name="unique">true</property>
                <property name="column">AUTHOR</property>
            </index>
									
        </indexes>

    </entity-descriptor>			

```

#### Windows Sample: DatabaseDescriptor.si.xml

```xml

    <entity-descriptor>

        <indexes table_name="BOOK" class_name="Siminov.Core.Sample.Model.Book">

            <index>
                <property name="name">BOOK_INDEX_BASED_ON_AUTHOR</property>
                <property name="unique">true</property>
                <property name="column">AUTHOR</property>
            </index>
									
        </indexes>

    </entity-descriptor>			

```


