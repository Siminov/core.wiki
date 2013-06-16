Siminov Framework provides easy configuration property in ApplicationDescriptor.si.xml file through which application developer can significantly improve the performance of siminov.

- _**load_initially**_: <i>TRUE/FALSE</i>, It is not mandatory field, and default value is FALSE.

***

![Siminov Template Application - ApplicationDescriptor.si.xml] (https://raw.github.com/Siminov/android-orm/doc-resources/github-wiki-resources/siminov_application_template_application_descriptor_load_example.png "Siminov Template Application - ApplicationDescriptor.si.xml")

***


Basically to map entity and database table, Siminov need DatabaseMappingDescriptor object which defines relation between entity and database table, this object is created by reading DatabaseMappingDescriptor.si.xml file defined by application.

- _**Lazy Initialization (load_initially = true)**_: If load initially is set to true then Siminov will load all descriptors at time of siminov initialization and will create all its corresponding DatabaseMappingDescriptor objects, and place them in resources layer of Siminov.

- _**Lazy Initialization (load_initially = false)**_: If load initially is set to false then Siminov will not load all descriptors at time of Siminov initialization. It will load descriptor only when it is required by Siminov.