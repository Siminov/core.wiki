Data Security plays important role when we talk about database. It protect your database from desctructive forces and the unwanted actions of unauthorized users.

Android SQLite does not provide any protection against your database. There are many third party security implementation's which application developer can use in their application to protect their database.

## Introduction
SQLCipher is an open source extension to SQLite that provides transparent 256-bit AES encryption of database le. SQLCipher has a small footprint and great performance so it's ideal for protecting embedded application databases and is well suited for mobile development.

Siminov provide implementation for SQLCipher database encryption security. Its easy and secured to use it.

Below are steps to make your application totally secured.

- Download SQLCipher from their website for android (http://sqlcipher.net/
downloads/).

- Configure SQLCipher in your application. Follow below steps:
    - (a). Copy <b>sqlcipher.jar</b>, <b>guava-r09.jar</b>, <b>commons-codec.jar</b> in your application libs folder.

***
![] (https://raw.github.com/Siminov/andiormdocres/master/document-resources/siminov_template_sqlcipher_application_setup_1.png)
***

    - (b). Copy dll file in your libs folder.

***
![] (https://raw.github.com/Siminov/andiormdocres/master/document-resources/siminov_template_sqlcipher_application_setup_2.png)
***

    - (c). Copy <b>icudt461.zip</b> in your application assets folder.

***
![] (https://raw.github.com/Siminov/andiormdocres/master/document-resources/siminov_template_sqlcipher_application_setup_3.png)
***

- Download and copy <b>Siminov SQLCipher</b> jar in application libs folder.

***
![] (https://raw.github.com/Siminov/andiorm/doc-resources/document-resources/siminov_sqlcipher_template_application_add_siminov_sqlcipher_jar.png?login=Siminov&token=8c15b447073904b1faa46f4742b305f6)
***

-  To configure SQLCipher with Siminov add type property as <b>sqlcipher</b> and <b>password</b> attribute in <b>DatabaseDescriptor.si.xml</b>.

***
![] (https://raw.github.com/Siminov/andiorm/doc-resources/document-resources/siminov_template_sqlcipher_application_sqlcipherdatabaseimpl_class_configure.png?login=Siminov&token=90b0f25ec9f339de0beaa9ba10d9b3a4)
***

> <b>Note</b>
> - For any future reference you can download <b>SIMINOV-SQLCIPHER-TEMPLATE</b> Application and can check how we have configured application with SQLCipher.

## Example: Siminov SQLCipher Template Application Structure

***
![] (https://raw.github.com/Siminov/andiorm/doc-resources/document-resources/siminov_template_sqlcipher_application_setup.png?login=Siminov&token=64ad15640cafa3fe0de627a3427c3413)
***