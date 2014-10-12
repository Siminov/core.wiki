Working with both Object-Oriented software and Relational Databases can be cumbersome and time consuming. Development costs are signicantly higher due to a paradigm mismatch between how data is represented in objects versus relational databases. Siminov is an Object/Relational Mapping solution for Android environments. The term
Object/Relational Mapping refers to the technique of mapping data from an object model representation to a relational data model representation (and visa versa). See http://www.en.wikipedia.org/wiki/Object-relational_mapping for a good high-level discussion.

> Note: While having a strong background in SQL is not required to use Android Siminov, having a basic understanding of the concepts can greatly help you understand Siminov more fully and quickly. Probably
the single best background is an understanding of data modeling principles. You might want to consider these resources as a good starting point: http://www.en.wikipedia.org/wiki/Data_modeling

Siminov not only takes care of the mapping from Java classes to database tables (and from Java data types to SQL data types), but also provides data query and retrieval facilities. It can signicantly reduce development time otherwise spent with manual data handling in SQLite. 

Siminov may not be the best solution for data-centric applications that only use stored procedures to implement the business logic in the database, it is most useful with object oriented domain models and business logic in the Java-based. However, Siminov can certainly help you to remove or encapsulate vendor-specic SQLite code and will help with the common task of result set translation from a tabular representation to a graph of objects.

### Get Involved
Use Siminov and report any bugs or issues you find. See https://www.github.com/Siminov/android-orm/issues for details. Try your hand at fixing some bugs or implementing enhancements. Help improve or translate this documentation. Contact us on the developer mailing list if you have interest. Spread the word. Let the rest of your organization know about the benets of Siminov.

### Getting Started Guide
New users may want to first look through the Siminov Getting Started Guide for basic information as well as tutorials. Even seasoned veterans may want to considering perusing the sections pertaining to build artifacts for any changes.