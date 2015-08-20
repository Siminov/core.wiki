Based on model variable type Core decides the data type of column.


## 1. Siminov Data-Types


- _**string**_: String class data type is converted to **TEXT** SQLite data type.

```xml

    <attribute>
        <property name="type">string</property>
    </attribute>

```


- _**primitive-integer**_: Primitive Integer data type is converted to **INTEGER** SQLite data type.

```xml

    <attribute>
        <property name="type">primitive-integer</property>
    </attribute>

```

- _**integer**_: Integer class data type is converted to **INTEGER** SQLite data type.

```xml

    <attribute>
        <property name="type">integer</property>
    </attribute>

```

- _**primitive-long**_: Primitive Long data type is converted to **INTEGER** SQLite data type.

```xml

    <attribute>
        <property name="type">primitive-long</property>
    </attribute>

```

- _**long**_: Long class data type is converted to **INTEGER** SQLite data type.

```xml

    <attribute>
        <property name="type">long</property>
    </attribute>

```


- _**primitive-float**_: Primitive Float data type is converted to **REAL** SQLite data type.

```xml

    <attribute>
        <property name="type">primitive-float</property>
    </attribute>

```

- _**float**_: Float class data type is converted to **REAL** SQLite data type.

```xml

    <attribute>
        <property name="type">float</property>
    </attribute>

```

- _**primitive-boolean**_: Primitive Boolean data type is converted to **NUMERIC** SQLite data type.

```xml

    <attribute>
        <property name="type">primitive-boolean</property>
    </attribute>

```

- _**boolean**_: Boolean class data type is converted to **NUMERIC** SQLite data type.

```xml

    <attribute>
        <property name="type">boolean</property>
    </attribute>

```


- _**primitive-byte**_: Primitive Byte array data type is converted to **NONE** SQLite data type.

```xml

    <attribute>
        <property name="type">primitive-byte</property>
    </attribute>

```

- _**byte**_: Byte class data type is converted to **NONE** SQLite data type.

```xml

    <attribute>
        <property name="type">byte</property>
    </attribute>

```


## 2. SQLite Data-Types

- _**INTEGER**_: This SQLite data type generally contain _INT_, _INTEGER_, _TINYINT_, _SMALLINT_, _MEDIUMINT_, _BIGINT_, _UNSIGNED BIG INT_, _INT2_, _INT8_.

- _**TEXT**_: This SQLite data type generally contain _CHARACTER(20)_, _VARCHAR(255)_, _VARYING CHARACTER(255)_, _NCHAR(55)_, _NATIVE CHARACTER(70)_, _NVARCHAR(100)_, _TEXT_, _CLOB_.

- _**REAL**_: This SQLite data type generally contain _REAL_, _DOUBLE_, _DOUBLE PRECISION_, _FLOAT_.

- _**NONE**_: This SQLite data type generally contain _BLOB_, _NO DATA TYPE SPECIFIED_.

- _**NUMERIC**_: This SQLite data type generally contain _NUMERIC_, _DECIMAL(10,5)_, _BOOLEAN_, _DATE_, _DATETIME_.