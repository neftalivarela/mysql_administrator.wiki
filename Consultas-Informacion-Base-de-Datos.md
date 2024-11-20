Puedes usar varias **vistas de diccionario de datos** para obtener información sobre la base de datos, tablas, columnas, usuarios y más. Estas vistas están disponibles en las bases de datos INFORMATION_SCHEMA y performance_schema, las cuales proporcionan metadatos sobre el entorno de MySQL. 

A continuación, se enumeran las vistas más comunes y sus usos:



## 1. Base de datos y tablas
### Listado de bases de datos disponibles:

    SELECT SCHEMA_NAME AS database_name
     FROM INFORMATION_SCHEMA.SCHEMATA;

### Información de tablas en una base de datos:

    SELECT TABLE_NAME, TABLE_TYPE, ENGINE, TABLE_ROWS, DATA_LENGTH, INDEX_LENGTH
     FROM INFORMATION_SCHEMA.TABLES
     WHERE TABLE_SCHEMA = 'nombre_base_de_datos';
***


> **TABLE_TYPE**: Puede ser BASE TABLE (tabla normal) o VIEW (vista).

> **ENGINE**: Muestra el motor de almacenamiento (InnoDB, MyISAM, etc.).


### Columnas de una tabla específica:

    SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE, COLUMN_DEFAULT, CHARACTER_MAXIMUM_LENGTH
    FROM INFORMATION_SCHEMA.COLUMNS
    WHERE TABLE_SCHEMA = 'nombre_base_de_datos'
      AND TABLE_NAME = 'nombre_tabla';

### Índices de una tabla:


    SELECT INDEX_NAME, COLUMN_NAME, NON_UNIQUE, INDEX_TYPE
    FROM INFORMATION_SCHEMA.STATISTICS
    WHERE TABLE_SCHEMA = 'nombre_base_de_datos'
    AND TABLE_NAME = 'nombre_tabla';

## 2. Vistas y procedimientos almacenados
### Listado de vistas en una base de datos:


    SELECT TABLE_NAME AS view_name
    FROM INFORMATION_SCHEMA.VIEWS
    WHERE TABLE_SCHEMA = 'nombre_base_de_datos';

### Definición de una vista:


    SELECT VIEW_DEFINITION
    FROM INFORMATION_SCHEMA.VIEWS
    WHERE TABLE_SCHEMA = 'nombre_base_de_datos'
    AND TABLE_NAME = 'nombre_vista';

### Listado de procedimientos almacenados y funciones:


    SELECT ROUTINE_NAME, ROUTINE_TYPE, DATA_TYPE, CREATED, LAST_ALTERED
    FROM INFORMATION_SCHEMA.ROUTINES
    WHERE ROUTINE_SCHEMA = 'nombre_base_de_datos';

## 3. Usuarios y permisos
### Listado de usuarios:


    SELECT User, Host FROM mysql.user;

### Privilegios otorgados a un usuario:


    SHOW GRANTS FOR 'nombre_usuario'@'localhost';

### Usuarios con acceso a una base de datos específica:


    SELECT GRANTEE, PRIVILEGE_TYPE
    FROM INFORMATION_SCHEMA.SCHEMA_PRIVILEGES
    WHERE TABLE_SCHEMA = 'nombre_base_de_datos';

## 4. Espacio en disco y rendimiento

### Espacio ocupado por tablas en una base de datos:


    SELECT TABLE_NAME, DATA_LENGTH, INDEX_LENGTH, (DATA_LENGTH + INDEX_LENGTH) AS total_size
    FROM INFORMATION_SCHEMA.TABLES
    WHERE TABLE_SCHEMA = 'nombre_base_de_datos';

### Tablas con consultas lentas:

    SELECT OBJECT_SCHEMA, OBJECT_NAME, COUNT_STAR, SUM_TIMER_WAIT
    FROM performance_schema.events_statements_summary_by_digest
    ORDER BY SUM_TIMER_WAIT DESC
    LIMIT 10;

## 5. Información de las conexiones actuales
### Usuarios conectados actualmente:


    SELECT USER, HOST, DB, COMMAND, TIME, STATE
    FROM INFORMATION_SCHEMA.PROCESSLIST;

### Número de conexiones activas por usuario:


    SELECT USER, COUNT(*) AS active_connections
    FROM INFORMATION_SCHEMA.PROCESSLIST
    GROUP BY USER;

## 6. Diagnóstico y variables de configuración

### Variables globales de configuración:

 
    SELECT VARIABLE_NAME, VARIABLE_VALUE
    FROM INFORMATION_SCHEMA.GLOBAL_VARIABLES;

### Estado global del servidor:


    SELECT VARIABLE_NAME, VARIABLE_VALUE
    FROM INFORMATION_SCHEMA.GLOBAL_STATUS;

### Consultas más lentas:


    SELECT DIGEST_TEXT, COUNT_STAR, SUM_TIMER_WAIT
    FROM performance_schema.events_statements_summary_by_digest
    WHERE SUM_TIMER_WAIT > 10000000000
    ORDER BY SUM_TIMER_WAIT DESC
    LIMIT 5;
