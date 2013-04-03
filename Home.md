# Siminov ORM (Object Relationship Mapping) - Android Wiki

> Siminov ORM is a open source Object/Relational Mapping solution for Android environments. It maps data from an object model representation to a relational data model representation (and visa versa).

> Siminov ORM not only takes care of the mapping from Java classes to database tables (and from Java data types to SQL data types), but also provides data query and retrieval facilities.

> - [Get Involved] (https://github.com/Siminov/andiorm/wiki/Preface)
> - [Getting Started Guide] (https://github.com/Siminov/andiorm/wiki/Preface)

## 1. Project Setup

### 1.1 Obtaining Siminov ORM

- [Release Bundle Downloads] (https://github.com/Siminov/andiorm/wiki/Release-Bundle-Downloads)

### 1.2 Setting Up Application

- [Using Siminov ORM Build] (https://github.com/Siminov/andiorm/wiki/Using-Siminov-ORM-Build)

## 2. Building Application

- [Configuring Application Descriptor] (https://github.com/Siminov/andiorm/wiki/Configuring-Application-Descriptor)
- [Configuring DatabaseDescriptor] (https://github.com/Siminov/andiorm/wiki/Configuring-Database-Descriptor)
- [Configuring Library Descriptor] (https://github.com/Siminov/andiorm/wiki/Configuring-Library-Descriptor)
- [Configuring Database Mapping Descriptor] (https://github.com/Siminov/andiorm/wiki/Configuring-Database-Mapping-Descriptor)
- [Configuring Database Mapping Descriptor - (Using Annotation)] (https://github.com/Siminov/andiorm/wiki/Configuring-Database-Mapping-Descriptor----Using-Annotation)

## 3. Start With Siminov

### 3.1 Initializing Siminov
- [Initializing] (https://github.com/Siminov/andiorm/wiki/Initializing-Siminov)
- [Lazy Initialization VS Initial Initialization] (https://github.com/Siminov/andiorm/wiki/Lazy-Initialization-VS-Initial-Initialization)

### 3.2 Handling Database
- [Handling Multiple Schema's] (https://github.com/Siminov/andiorm/wiki/Handling-Multiple-Schema's)


## 4. Event Notifiers

- [ISiminov Events] (https://github.com/Siminov/andiorm/wiki/ISiminov-Event)
- [IDatabase Events] (https://github.com/Siminov/andiorm/wiki/IDatabase-Event)


## 5. Database API's

### 5.2 Database Types
- [Java - SQLite] (https://github.com/Siminov/andiorm/wiki/Java-to-SQLite-(Data-Types)

### 5.3 Basic Database APS's
- [Create Database] (https://github.com/Siminov/andiorm/wiki/Create-Database)
- [Drop Database] (https://github.com/Siminov/andiorm/wiki/Drop-Database)
- [Create Table] (https://github.com/Siminov/andiorm/wiki/Create-Table)
- [Drop Table] (https://github.com/Siminov/andiorm/wiki/Drop-Table)
- [Create Index] (https://github.com/Siminov/andiorm/wiki/Create-Index)
- [Drop Index] (https://github.com/Siminov/andiorm/wiki/Drop-Index)
- [Fetch] (https://github.com/Siminov/andiorm/wiki/Fetch)
- [Save] (https://github.com/Siminov/andiorm/wiki/Save)
- [Update] (https://github.com/Siminov/andiorm/wiki/Update)
- [Save Or Update] (https://github.com/Siminov/andiorm/wiki/Save-Or-Update)
- [Delete] (https://github.com/Siminov/andiorm/wiki/Delete)

### 5.4 Database Utils API's
- [Get Database Descriptor] (https://github.com/Siminov/andiorm/wiki/Get-Database-Descriptor)
- [Get Database Mapping Descriptor] (https://github.com/Siminov/andiorm/wiki/Get-Database-Mapping-Descriptor)
- [Get Table Name] (https://github.com/Siminov/andiorm/wiki/Get-Table-Name)
- [Get Column Names] (https://github.com/Siminov/andiorm/wiki/Get-Column-Names)
- [Get Column Values] (https://github.com/Siminov/andiorm/wiki/Get-Column-Values)
- [Get Column Types] (https://github.com/Siminov/andiorm/wiki/Get-Column-Types)
- [Get Primary Keys] (https://github.com/Siminov/andiorm/wiki/Get-Primary-Keys)
- [Get Mandatory Fields] (https://github.com/Siminov/andiorm/wiki/Get-Mandatory-Fields)
- [Get Unique Fields] (https://github.com/Siminov/andiorm/wiki/Get-Unique-Fields)
- [Get Foreign Keys] (https://github.com/Siminov/andiorm/wiki/Get-Foreign-Keys)

### 5.5 Database Aggregation API's
- [Count] (https://github.com/Siminov/andiorm/wiki/Count)
- [Average] (https://github.com/Siminov/andiorm/wiki/Average)
- [Sum] (https://github.com/Siminov/andiorm/wiki/Sum)
- [Total] (https://github.com/Siminov/andiorm/wiki/Total)
- [Minimum] (https://github.com/Siminov/andiorm/wiki/Minimum)
- [Maximum] (https://github.com/Siminov/andiorm/wiki/Maximum)
- [Group Concat] (https://github.com/Siminov/andiorm/wiki/Group-Concat)

### 5.6 Database Transaction API's
- [Begin Transaction] (https://github.com/Siminov/andiorm/wiki/Begin-Transaction)
- [Commit Transaction] (https://github.com/Siminov/andiorm/wiki/Commit-Transaction)
- [End Transaction] (https://github.com/Siminov/andiorm/wiki/End-Transaction)

### 5.7 Handling Database Relationship's
- [One to One] (https://github.com/Siminov/andiorm/wiki/One-to-One)
- [One to Many] (https://github.com/Siminov/andiorm/wiki/One-to-Many)
- [Many to One] (https://github.com/Siminov/andiorm/wiki/Many-to-One)
- [Many to Many] (https://github.com/Siminov/andiorm/wiki/Many-to-Many)


### 5.8 Making Transaction Thread Safe
- [How It Works] (https://github.com/Siminov/andiorm/wiki/Making-Transaction-Thread-Safe)

### 5.9 Preparing Where Clause
- [How To Use] (https://github.com/Siminov/andiorm/wiki/Preparing-Where-Clause)

### 5.10 Implementing IDatabase Interface
- [How To Implement] (https://github.com/Siminov/andiorm/wiki/Implementing-IDatabase-Interface)

## 6. Database Encryption

- [SQLCipher] (https://github.com/Siminov/andiorm/wiki/SQLCipher)

## 7. Database Layer

- [IDatabase Interface] (https://github.com/Siminov/andiorm/wiki/IDatabase-Interface)
- [IDataTypeHandler Interface] (https://github.com/Siminov/andiorm/wiki/IDataTypeHandler-Interface)
- [IQueryBuilder Interface] (https://github.com/Siminov/andiorm/wiki/IQueryBuilder-Interface)

## 7. Handling Libraries

- [Setting Up A Library Project] (https://github.com/Siminov/andiorm/wiki/Setting-Up-A-Library-Project)
- [Referencing A Library Project] (https://github.com/Siminov/andiorm/wiki/Referencing-A-Library-Project)
- [Configure Application With Library] (https://github.com/Siminov/andiorm/wiki/Configure-Application-With-Library)

## 8. Exceptions
- [Siminov Exception] (https://github.com/Siminov/andiorm/wiki/Siminov-Exception)
- [Deployment Exception] (https://github.com/Siminov/andiorm/wiki/Deployment-Exception)
- [Database Exception] (https://github.com/Siminov/andiorm/wiki/Database-Exception)

## 9. Siminov Architecture

- [Deployment Layer] (https://github.com/Siminov/andiorm/wiki/Deployment-Layer)
- [Resources Layer] (https://github.com/Siminov/andiorm/wiki/Resources-Layer)
- [Database Layer] (https://github.com/Siminov/andiorm/wiki/Database-Layer)
- [Model And Annotation Layer] (https://github.com/Siminov/andiorm/wiki/Model-and-Annotation-Layer)
- [Parser Layer] (https://github.com/Siminov/andiorm/wiki/Parser-Layer)
- [Utils Layer] (https://github.com/Siminov/andiorm/wiki/Utils-Layer)


[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/7a4fa4337bbaef7efea367892bcc7e12 "githalytics.com")](http://githalytics.com/Siminov/andiorm)