# Siminov ORM (Object Relationship Mapping) - Android Wiki 

> Siminov ORM is a open source Object/Relational Mapping solution for Android environments. It maps data from an object model representation to a relational data model representation (and visa versa).

> Siminov ORM not only takes care of the mapping from Java classes to database tables (and from Java data types to SQL data types), but also provides data query and retrieval facilities.

> - [Get Involved] (https://github.com/Siminov/android-orm/wiki/Preface)

## 1. Project Setup

### 1.1 Obtaining Siminov ORM

- [Release Bundle Downloads] (https://github.com/Siminov/android-orm/wiki/Release-Bundle-Downloads)

### 1.2 Setting Up Application

- [Using Siminov ORM Build] (https://github.com/Siminov/android-orm/wiki/Using-Siminov-ORM-Build)

## 2. Building Application

- [Siminov Descriptors] (https://github.com/Siminov/android-orm/wiki/Siminov-Descriptors)
- [Configuring Application Descriptor] (https://github.com/Siminov/android-orm/wiki/Configuring-Application-Descriptor)
- [Configuring DatabaseDescriptor] (https://github.com/Siminov/android-orm/wiki/Configuring-Database-Descriptor)
- [Configuring Library Descriptor] (https://github.com/Siminov/android-orm/wiki/Configuring-Library-Descriptor)
- [Configuring Database Mapping Descriptor] (https://github.com/Siminov/android-orm/wiki/Configuring-Database-Mapping-Descriptor)
- [Configuring Database Mapping Descriptor - (Using Annotation)] (https://github.com/Siminov/android-orm/wiki/Configuring-Database-Mapping-Descriptor----Using-Annotation)

## 3. Start With Siminov

### 3.1 Initializing Siminov
- [Initializing] (https://github.com/Siminov/android-orm/wiki/Initializing-Siminov)
- [Lazy Initialization VS Initial Initialization] (https://github.com/Siminov/android-orm/wiki/Lazy-Initialization-VS-Initial-Initialization)

### 3.2 Handling Database
- [Handling Multiple Schema's] (https://github.com/Siminov/android-orm/wiki/Handling-Multiple-Schema's)


## 4. Event Notifiers

- [ISiminov Events] (https://github.com/Siminov/android-orm/wiki/ISiminov-Event)
- [IDatabase Events] (https://github.com/Siminov/android-orm/wiki/IDatabase-Event)


## 5. Database API's

#### 5.1 Data Types
- [Java - SQLite] (https://github.com/Siminov/android-orm/wiki/Java-to-SQLite-Data-Types)

#### 5.2 Basic Database APS's
- [Create Database] (https://github.com/Siminov/android-orm/wiki/Create-Database)
- [Drop Database] (https://github.com/Siminov/android-orm/wiki/Drop-Database)
- [Create Table] (https://github.com/Siminov/android-orm/wiki/Create-Table)
- [Drop Table] (https://github.com/Siminov/android-orm/wiki/Drop-Table)
- [Create Index] (https://github.com/Siminov/android-orm/wiki/Create-Index)
- [Drop Index] (https://github.com/Siminov/android-orm/wiki/Drop-Index)
- [Select] (https://github.com/Siminov/android-orm/wiki/Select)
- [Save] (https://github.com/Siminov/android-orm/wiki/Save)
- [Update] (https://github.com/Siminov/android-orm/wiki/Update)
- [Save Or Update] (https://github.com/Siminov/android-orm/wiki/Save-Or-Update)
- [Delete] (https://github.com/Siminov/android-orm/wiki/Delete)

#### 5.3 Database Utils API's
- [Get Database Descriptor] (https://github.com/Siminov/android-orm/wiki/Get-Database-Descriptor)
- [Get Database Mapping Descriptor] (https://github.com/Siminov/android-orm/wiki/Get-Database-Mapping-Descriptor)
- [Get Table Name] (https://github.com/Siminov/android-orm/wiki/Get-Table-Name)
- [Get Column Names] (https://github.com/Siminov/android-orm/wiki/Get-Column-Names)
- [Get Column Values] (https://github.com/Siminov/android-orm/wiki/Get-Column-Values)
- [Get Column Types] (https://github.com/Siminov/android-orm/wiki/Get-Column-Types)
- [Get Primary Keys] (https://github.com/Siminov/android-orm/wiki/Get-Primary-Keys)
- [Get Mandatory Fields] (https://github.com/Siminov/android-orm/wiki/Get-Mandatory-Fields)
- [Get Unique Fields] (https://github.com/Siminov/android-orm/wiki/Get-Unique-Fields)
- [Get Foreign Keys] (https://github.com/Siminov/android-orm/wiki/Get-Foreign-Keys)

#### 5.4 Database Aggregation API's
- [Count] (https://github.com/Siminov/android-orm/wiki/Count)
- [Average] (https://github.com/Siminov/android-orm/wiki/Average)
- [Sum] (https://github.com/Siminov/android-orm/wiki/Sum)
- [Total] (https://github.com/Siminov/android-orm/wiki/Total)
- [Minimum] (https://github.com/Siminov/android-orm/wiki/Minimum)
- [Maximum] (https://github.com/Siminov/android-orm/wiki/Maximum)
- [Group Concat] (https://github.com/Siminov/android-orm/wiki/Group-Concat)

#### 5.5 Database Transaction API's
- [Begin Transaction] (https://github.com/Siminov/android-orm/wiki/Begin-Transaction)
- [Commit Transaction] (https://github.com/Siminov/android-orm/wiki/Commit-Transaction)
- [End Transaction] (https://github.com/Siminov/android-orm/wiki/End-Transaction)

#### 5.6 Handling Database Relationship's
- [One to One] (https://github.com/Siminov/android-orm/wiki/One-to-One)
- [One to Many] (https://github.com/Siminov/android-orm/wiki/One-to-Many)
- [Many to One] (https://github.com/Siminov/android-orm/wiki/Many-to-One)
- [Many to Many] (https://github.com/Siminov/android-orm/wiki/Many-to-Many)


#### 5.7 Making Transaction Thread Safe
- [How It Works] (https://github.com/Siminov/android-orm/wiki/Making-Transaction-Thread-Safe)

## 6. Database Upgradation

- [Siminov Database Version Handling] (https://github.com/Siminov/android-orm/wiki/Database-Upgradation)

## 6. Database Encryption

- [SQLCipher] (https://github.com/Siminov/android-orm/wiki/SQLCipher)

## 7. Database Layer

- [IDatabase Interface] (https://github.com/Siminov/android-orm/wiki/IDatabase-Interface)
- [IDataTypeHandler Interface] (https://github.com/Siminov/android-orm/wiki/IDataTypeHandler-Interface)
- [IQueryBuilder Interface] (https://github.com/Siminov/android-orm/wiki/IQueryBuilder-Interface)

## 7. Handling Libraries

- [Setting Up A Library Project] (https://github.com/Siminov/android-orm/wiki/Setting-Up-A-Library-Project)
- [Referencing A Library Project] (https://github.com/Siminov/android-orm/wiki/Referencing-A-Library-Project)
- [Configure Application With Library] (https://github.com/Siminov/android-orm/wiki/Configure-Application-With-Library)

## 8. Exceptions
- [Siminov Exception] (https://github.com/Siminov/android-orm/wiki/Siminov-Exception)
- [Deployment Exception] (https://github.com/Siminov/android-orm/wiki/Deployment-Exception)
- [Database Exception] (https://github.com/Siminov/android-orm/wiki/Database-Exception)

## 9. Siminov Architecture

- [Deployment Layer] (https://github.com/Siminov/android-orm/wiki/Deployment-Layer)
- [Resources Layer] (https://github.com/Siminov/android-orm/wiki/Resources-Layer)
- [Database Layer] (https://github.com/Siminov/android-orm/wiki/Database-Layer)
- [Model And Annotation Layer] (https://github.com/Siminov/android-orm/wiki/Model-and-Annotation-Layer)
- [Parser Layer] (https://github.com/Siminov/android-orm/wiki/Parser-Layer)
- [Utils Layer] (https://github.com/Siminov/android-orm/wiki/Utils-Layer)


[![githalytics.com alpha](https://cruel-carlota.pagodabox.com/3601cb9bfc8cadf6cc5899fb89bd8649 "githalytics.com")](http://githalytics.com/Siminov/android-orm)