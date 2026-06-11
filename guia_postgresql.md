# Guía Completa de PostgreSQL
**Basada en el material del curso — Dra. María del Pilar Ángeles, UNAM**

---

## Tabla de contenido

1. [Introducción: Sistemas de Información](#1-introducción-sistemas-de-información)
2. [Bases de datos — Conceptos clave](#2-bases-de-datos--conceptos-clave)
3. [SQL: Panorama general](#3-sql-panorama-general)
4. [PostgreSQL: Conectarse y navegar con `psql`](#4-postgresql-conectarse-y-navegar-con-psql)
5. [DDL — Lenguaje de Definición de Datos](#5-ddl--lenguaje-de-definición-de-datos)
6. [DML — Lenguaje de Manipulación de Datos](#6-dml--lenguaje-de-manipulación-de-datos)
7. [DQL — Consultas (SELECT)](#7-dql--consultas-select)
8. [DCL — Control de Datos (Transacciones y Permisos)](#8-dcl--control-de-datos-transacciones-y-permisos)
9. [JOINs](#9-joins)
10. [Funciones agregadas y GROUP BY / HAVING](#10-funciones-agregadas-y-group-by--having)
11. [Subconsultas](#11-subconsultas)
12. [Funciones de cadena, fecha y otras funciones de un solo registro](#12-funciones-de-cadena-fecha-y-otras-funciones-de-un-solo-registro)
13. [Índices](#13-índices)
14. [Ejercicios de práctica](#14-ejercicios-de-práctica)
15. [Apéndice: Conectar PostgreSQL con Python](#15-apéndice-conectar-postgresql-con-python)

---

## 1. Introducción: Sistemas de Información

Un **Sistema de Información** es un conjunto organizado de recursos informáticos, personas, datos y procesos que interactúan para procesar y producir información dentro de una organización.

### OLTP vs OLAP

| Característica | OLTP (Transaccional) | OLAP (Analítico) |
|---|---|---|
| Objetivo | Operaciones rutinarias (altas, bajas, cambios) | Análisis y toma de decisiones |
| Volumen de transacciones | Muchas transacciones de poca info | Pocas consultas de mucha info |
| Usuarios | Nivel operativo | Mandos intermedios y alta gerencia |
| Ejemplo | Sistema de ventas, nómina | Reportes gerenciales, BI |

---

## 2. Bases de datos — Conceptos clave

Una **base de datos** es un conjunto de datos organizados para facilitar el acceso, gestión y actualización.

### Características fundamentales

- **Seguridad**: los datos deben estar resguardados contra accesos no autorizados.
- **Concurrencia**: múltiples usuarios pueden acceder simultáneamente.
- **Integridad**: los datos deben ser veraces y correctos.

### Propiedades CIA de la seguridad

- **Confidencialidad**: prevenir divulgación a personas no autorizadas.
- **Integridad**: los datos son veraces y no han sido alterados.
- **Disponibilidad**: la información está accesible cuando se necesita.

---

## 3. SQL: Panorama general

SQL se divide en cuatro sub-lenguajes:

| Sub-lenguaje | Siglas | Comandos principales |
|---|---|---|
| Definición de Datos | DDL | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` |
| Manipulación de Datos | DML | `INSERT`, `UPDATE`, `DELETE`, `MERGE` |
| Consulta de Datos | DQL | `SELECT` |
| Control de Datos | DCL | `COMMIT`, `ROLLBACK`, `GRANT`, `REVOKE` |

---

## 4. PostgreSQL: Conectarse y navegar con `psql`

### Conectarse a una base de datos

```bash
# Forma explícita
psql -h localhost -U username -d databasename

# Forma con cadena de conexión completa
psql "dbname=mibd host=localhost user=usuario password=clave port=5432 sslmode=require"
```

### Comandos internos de `psql` (meta-comandos)

```sql
\l              -- Listar todas las bases de datos
\c dbname       -- Cambiar/conectarse a otra base de datos
\dt             -- Listar tablas en la base de datos actual
\dt+            -- Listar tablas con información adicional (tamaño, etc.)
\d tablename    -- Describir estructura de una tabla
\dn             -- Listar todos los esquemas
\df             -- Listar todas las funciones
\timing         -- Activar/desactivar medición de tiempo en consultas
\e              -- Abrir editor de texto externo
\?              -- Ayuda de meta-comandos
\h              -- Ayuda de comandos SQL
\q              -- Salir del shell de psql
```

> **Tip**: El prompt `cursodb=#` indica que estás conectado como superusuario. `cursodb=>` indica usuario normal.

---

## 5. DDL — Lenguaje de Definición de Datos

### 5.1 Bases de datos

#### Crear una base de datos

```sql
CREATE DATABASE nombre_bd;
```

Desde la línea de comandos del sistema operativo:

```bash
createdb nombre_bd
# o con opciones:
createdb -h localhost -U postgres nombre_bd "Descripción opcional"
```

#### Eliminar una base de datos

```sql
DROP DATABASE nombre_bd;
DROP DATABASE IF EXISTS nombre_bd;  -- No lanza error si no existe
```

Desde terminal:

```bash
dropdb -h localhost -p 5432 -U postgres nombre_bd
```

> ⚠️ Solo el propietario puede borrar la BD, y **nadie debe estar conectado** a ella en ese momento.

---

### 5.2 Esquemas

Un **esquema** es una colección de tablas, vistas, índices, secuencias y funciones dentro de una base de datos. Son análogos a los directorios del sistema de archivos, pero **no se pueden anidar**.

```sql
-- Crear esquema
CREATE SCHEMA nombre_esquema;

-- Borrar esquema vacío
DROP SCHEMA nombre_esquema;

-- Borrar esquema con todo su contenido
DROP SCHEMA nombre_esquema CASCADE;
```

---

### 5.3 Tipos de datos comunes en PostgreSQL

| Categoría | Tipos |
|---|---|
| Enteros | `SMALLINT`, `INTEGER` / `INT`, `BIGINT`, `SERIAL` (auto-incremento) |
| Decimales | `NUMERIC(p,s)`, `REAL`, `DOUBLE PRECISION` |
| Texto | `CHAR(n)`, `VARCHAR(n)`, `TEXT` |
| Fecha/Hora | `DATE`, `TIME`, `TIMESTAMP`, `INTERVAL` |
| Booleano | `BOOLEAN` |

---

### 5.4 Crear tablas

```sql
CREATE TABLE nombre_tabla (
    columna1  tipo_dato  [DEFAULT valor]  [constraint],
    columna2  tipo_dato,
    ...
    [CONSTRAINT nombre_constraint tipo_constraint (columna)]
);
```

#### Ejemplo básico

```sql
CREATE TABLE COMPANY (
    ID       INT     PRIMARY KEY NOT NULL,
    NAME     TEXT    NOT NULL,
    AGE      INT     NOT NULL,
    ADDRESS  CHAR(50),
    SALARY   REAL
);
```

#### Convenciones para nombres

- Debe empezar con una letra.
- Entre 1 y 30 caracteres.
- Solo `A-Z`, `a-z`, `0-9`, `_`, `$`, `#`.
- No puede duplicar el nombre de otro objeto del mismo usuario.
- No puede ser una palabra reservada de PostgreSQL.

---

### 5.5 Constraints (Restricciones de integridad)

#### NOT NULL

```sql
CREATE TABLE friend (
    phone      VARCHAR(15)  NOT NULL,
    last_name  VARCHAR(25)
);
```

#### UNIQUE

```sql
telefono VARCHAR(10) UNIQUE
```

#### PRIMARY KEY

```sql
CREATE TABLE Proveedores (
    CodigoProveedor   INTEGER       NOT NULL,
    NombreProveedor   VARCHAR(60)   NOT NULL,
    CodigoCiudad      INTEGER       NOT NULL,
    CONSTRAINT Proveedores_pk PRIMARY KEY (CodigoProveedor)
);
```

#### FOREIGN KEY

```sql
id_departamento NUMERIC(7)
CONSTRAINT p_personal_dept_id_fk
REFERENCES p_departamento(id)
```

Cláusulas de integridad referencial:

| Cláusula | Comportamiento |
|---|---|
| `ON DELETE CASCADE` | Borra también los hijos al borrar el padre |
| `ON DELETE RESTRICT` | Previene borrar una fila referenciada |
| `NO ACTION` | Genera error si existe fila referenciada |
| `SET NULL` | Pone NULL en la FK del hijo |
| `SET DEFAULT` | Pone el valor por defecto en la FK del hijo |

```sql
CREATE TABLE appts (
    apptid    SERIAL  NOT NULL  PRIMARY KEY,
    pid       INT     NOT NULL
              CONSTRAINT appt_ref_pers
              REFERENCES pers
              ON UPDATE CASCADE
              ON DELETE CASCADE DEFERRABLE,
    apptsubj  TEXT    NOT NULL,
    apptdate  DATE    NOT NULL
);
```

> `DEFERRABLE`: permite violar temporalmente la integridad dentro de una transacción, siempre que se resuelva antes del `COMMIT`.

#### CHECK

```sql
SALARY REAL CHECK (SALARY > 0)
```

#### Ejemplo completo con varios constraints

```sql
CREATE TABLE p_departamento (
    id           NUMERIC(7)   CONSTRAINT p_departamento_id_pk PRIMARY KEY,
    descripcion  VARCHAR(25)  CONSTRAINT p_departamento_nombre_nn NOT NULL,
    id_localidad NUMERIC(7)   REFERENCES p_localidad,
    CONSTRAINT s_dept_localidad_uk UNIQUE (descripcion, id_localidad)
);
```

---

### 5.6 Modificar tablas con ALTER TABLE

#### Agregar una columna

```sql
ALTER TABLE tabla
ADD columna tipo_dato [DEFAULT valor] [NOT NULL];

-- Ejemplo:
ALTER TABLE p_localidad
ADD comentario VARCHAR(255);
```

> Si la tabla ya tiene registros, la nueva columna empieza como NULL, por lo tanto **no se puede aplicar NOT NULL directamente** al agregarla.

#### Modificar el tipo de una columna

```sql
ALTER TABLE nombre_tabla
ALTER COLUMN nombre_columna TYPE nuevo_tipo;

-- Ejemplo:
ALTER TABLE p_personal
ALTER COLUMN cargo TYPE VARCHAR(50);
```

#### Borrar una columna

```sql
ALTER TABLE tablename DROP COLUMN nombre_columna;
-- Con CASCADE si la columna participa en constraints:
ALTER TABLE tablename DROP COLUMN nombre_columna CASCADE;
```

#### Agregar un constraint

```sql
ALTER TABLE tabla
ADD CONSTRAINT nombre_constraint tipo_constraint (columna);

-- Ejemplo: agregar FK
ALTER TABLE p_personal
ADD CONSTRAINT s_per_superior_id_fk
FOREIGN KEY (id_superior) REFERENCES p_personal(id);
```

#### Borrar un constraint

```sql
ALTER TABLE p_personal DROP CONSTRAINT s_per_superior_id_fk;

-- Con CASCADE (borra también la FK asociada):
ALTER TABLE p_departamento DROP CONSTRAINT MyPrimaryKey CASCADE;
```

#### Renombrar una tabla

```sql
ALTER TABLE nombre_actual RENAME TO nuevo_nombre;
```

---

### 5.7 Borrar y vaciar tablas

```sql
-- Borrar tabla completa (estructura + datos)
DROP TABLE nombre_tabla;

-- Solo borrar datos (conserva la estructura) — DDL, hace COMMIT automático
TRUNCATE TABLE p_suministro;
```

---

## 6. DML — Lenguaje de Manipulación de Datos

### 6.1 INSERT

```sql
-- Insertar una fila especificando todas las columnas en orden
INSERT INTO p_departamento VALUES (12, 'FINANZAS', 2);

-- Insertar especificando columnas (recomendado)
INSERT INTO p_departamento (id, descripcion)
VALUES (12, 'FINANZAS');

-- NULL explícito
INSERT INTO p_departamento VALUES (14, 'FINANZAS', NULL);
```

#### Funciones útiles al insertar

```sql
-- Fecha y hora actuales
INSERT INTO p_personal (id, nombre, apellido, salario, fecha_inicio)
VALUES (26, 'Carlos', 'Sosa', NULL, CURRENT_DATE);

-- Fecha específica con TO_DATE
INSERT INTO p_personal (id, nombre, apellido, salario, costoxhora, fecha_inicio)
VALUES (26, 'Juliana', 'Dominguez', 20000, 89,
        TO_DATE('01-01-2007 08:00', 'DD-MM-YYYY HH:MI'));
```

#### Insertar desde otra tabla (INSERT + SELECT)

```sql
INSERT INTO historico (id, apellido, salario, cargo, fecha_inicio)
SELECT id, apellido, salario, cargo, fecha_inicio
FROM p_personal
WHERE fecha_inicio < '01-01-2001';
```

> Cuando se usa subquery en INSERT, **no se usa la cláusula VALUES**.

---

### 6.2 UPDATE

```sql
UPDATE tabla
SET columna = valor [, columna2 = valor2]
WHERE condicion;
```

```sql
-- Transferir empleado 2 al departamento 10
UPDATE p_personal
SET id_departamento = 10
WHERE id = 2;

-- Actualizar múltiples columnas
UPDATE p_personal
SET id_departamento = 32, salario = 2550
WHERE id = 1;

-- UPDATE con subconsulta
UPDATE p_personal
SET costoxhora = (SELECT MIN(costoxhora) FROM p_personal)
WHERE costoxhora IS NULL;
```

> ⚠️ **Sin la cláusula WHERE, se actualizan TODAS las filas.**

---

### 6.3 DELETE

```sql
DELETE FROM nombre_tabla WHERE condicion;

-- Ejemplo:
DELETE FROM p_personal
WHERE fecha_inicio < TO_DATE('01-01-2001', 'DD-MM-YYYY');
```

> ⚠️ **Sin WHERE se borran TODAS las filas.**

---

### 6.4 MERGE

Permite actualizar o insertar según si la fila ya existe.

```sql
MERGE INTO bonificacion B
USING p_personal E
ON (B.id_empleado = E.id)
WHEN MATCHED THEN
    UPDATE SET B.bonificacion = ROUND(E.salario * NVL(E.porc_bonificacion, 0) / 100)
WHEN NOT MATCHED THEN
    INSERT (B.id_empleado, B.bonificacion)
    VALUES (E.id, ROUND(E.salario * NVL(E.porc_bonificacion, 0) / 100));
```

---

## 7. DQL — Consultas (SELECT)

### 7.1 Sintaxis completa

```sql
SELECT [DISTINCT] columna1, columna2, expresion [AS alias], ...
FROM tabla
[WHERE condicion]
[GROUP BY columna]
[HAVING condicion_de_grupo]
[ORDER BY columna [ASC | DESC]];
```

> El orden de procesamiento interno de SQL: `FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY`.

---

### 7.2 SELECT básico

```sql
-- Seleccionar todo
SELECT * FROM p_departamento;

-- Columnas específicas
SELECT id_departamento, apellido, id_superior
FROM p_personal;

-- Con expresión aritmética y alias
SELECT apellido, salario * 12 AS salario_anual
FROM p_personal;

-- Eliminar duplicados
SELECT DISTINCT salario FROM p_personal;

-- Concatenación de cadenas
SELECT nombre || ' ' || apellido AS nombre_completo
FROM p_personal;
```

---

### 7.3 WHERE y operadores

```sql
-- Comparación simple
SELECT apellido, salario * 12
FROM p_personal
WHERE salario * 12 > 1500000;

-- BETWEEN
SELECT nombre, apellido, fecha_inicio
FROM p_personal
WHERE fecha_inicio BETWEEN '09-may-91' AND '17-jun-91';

-- IN
SELECT id, descripcion, id_localidad
FROM p_departamento
WHERE id_localidad IN (1, 3);

-- LIKE (% = cero o más caracteres, _ = un carácter)
SELECT apellido FROM p_personal
WHERE apellido LIKE 'M%';

-- IS NULL
SELECT * FROM p_personal WHERE costoxhora IS NULL;

-- Operadores lógicos
SELECT * FROM p_personal
WHERE salario > 5000 AND id_departamento = 10;
```

#### Operadores de comparación

| Operador | Descripción |
|---|---|
| `=`, `<>`, `!=`, `/\=` | Igual, diferente |
| `>`, `>=`, `<`, `<=` | Mayor/menor que |
| `BETWEEN ... AND ...` | Rango inclusivo |
| `IN (lista)` | Pertenece a lista |
| `LIKE` | Patrón de cadena |
| `IS NULL` / `IS NOT NULL` | Valor nulo |
| `NOT BETWEEN`, `NOT IN`, `NOT LIKE` | Negaciones |

---

### 7.4 ORDER BY

```sql
SELECT apellido, id_departamento, salario * 12 AS salAnual
FROM p_personal
ORDER BY id_departamento, salAnual DESC;

-- Ordenar por posición de columna en SELECT
SELECT apellido, salario * 12
FROM p_personal
ORDER BY 2;
```

---

## 8. DCL — Control de Datos (Transacciones y Permisos)

### 8.1 Transacciones

Los comandos de control de transacciones aplican **solo a DML** (`INSERT`, `UPDATE`, `DELETE`). Los DDL hacen `COMMIT` automático.

```sql
BEGIN;               -- o BEGIN TRANSACTION;

DELETE FROM p_personal WHERE cargo = 'JEFE';

ROLLBACK;            -- Revertir todos los cambios del BEGIN
-- o
COMMIT;              -- Confirmar todos los cambios del BEGIN
-- o
END TRANSACTION;
```

#### Ejemplo completo

```sql
-- Transacción con rollback
BEGIN;
DELETE FROM p_personal WHERE cargo = 'JEFE';
ROLLBACK;  -- Los datos NO se borran

-- Transacción con commit
BEGIN;
DELETE FROM p_personal WHERE cargo = 'JEFE';
COMMIT;    -- Los datos SÍ se borran permanentemente
```

---

### 8.2 GRANT y REVOKE

```sql
-- Tipos de privilegios: SELECT, INSERT, UPDATE, DELETE, TRUNCATE,
--                       REFERENCES, TRIGGER, CREATE, CONNECT, TEMPORARY, EXECUTE

-- Crear usuario
CREATE USER manisha WITH PASSWORD 'password';

-- Otorgar privilegios
GRANT ALL ON COMPANY TO manisha;
GRANT SELECT, INSERT ON p_personal TO manisha;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO PUBLIC;

-- Revocar privilegios
REVOKE ALL ON COMPANY FROM manisha;

-- Borrar usuario
DROP USER manisha;
```

#### Sintaxis general

```sql
GRANT privilegio [, ...] ON objeto [, ...]
TO { PUBLIC | GROUP grupo | usuario };

REVOKE privilegio [, ...] ON objeto [, ...]
FROM { PUBLIC | GROUP grupo | usuario };
```

---

## 9. JOINs

### 9.1 INNER JOIN

Retorna solo las filas que tienen correspondencia en **ambas** tablas.

```sql
-- Sintaxis SQL:1999
SELECT t1.col1, t2.col2
FROM tabla1 t1
INNER JOIN tabla2 t2
ON t1.campo_comun = t2.campo_comun;

-- Sintaxis clásica (equivalente)
SELECT p.id, p.nombre, d.descripcion
FROM p_personal p, p_departamento d
WHERE p.id_departamento = d.id;
```

### 9.2 NATURAL JOIN

Se une automáticamente por todas las columnas con el mismo nombre.

```sql
SELECT id, nombre, id_coord, nombre_coordinacion
FROM departamento NATURAL JOIN coordinacion;
```

> No se debe usar alias en columnas ni tablas con NATURAL JOIN.

### 9.3 LEFT / RIGHT / FULL OUTER JOIN

```sql
-- LEFT OUTER JOIN: todos los de la izquierda, con o sin pareja
SELECT e.id, e.apellido, d.descripcion
FROM p_personal e
LEFT OUTER JOIN p_departamento d
ON d.id = e.id_departamento;

-- RIGHT OUTER JOIN: todos los de la derecha
SELECT e.id, e.apellido, d.descripcion
FROM p_personal e
RIGHT OUTER JOIN p_departamento d
ON d.id = e.id_departamento
ORDER BY e.id;

-- FULL OUTER JOIN: todos de ambas tablas
SELECT e.id, e.apellido, d.descripcion
FROM p_personal e
FULL OUTER JOIN p_departamento d
ON d.id = e.id_departamento
ORDER BY e.id;
```

### 9.4 SELF JOIN

Unir una tabla consigo misma, simulando dos instancias con alias.

```sql
SELECT funcionario.apellido || ' trabaja para ' || jefe.apellido
FROM p_personal funcionario
JOIN p_personal jefe
ON (jefe.id = funcionario.id_superior);
```

### 9.5 CROSS JOIN (Producto Cartesiano)

Combina cada fila de la primera tabla con cada fila de la segunda.

```sql
SELECT * FROM tabla1 CROSS JOIN tabla2;
-- equivalente a:
SELECT * FROM tabla1, tabla2;
```

### 9.6 Non-Equijoin

Join donde la condición usa un operador diferente a `=`.

```sql
SELECT e.nombre, e.apellido, e.salario
FROM p_personal e, p_nivelsalario n
WHERE e.salario BETWEEN n.salario_minimo AND n.salario_maximo;
```

---

## 10. Funciones agregadas y GROUP BY / HAVING

### 10.1 Funciones agregadas

| Función | Descripción |
|---|---|
| `COUNT(*)` | Cuenta todas las filas |
| `COUNT(col)` | Cuenta filas no nulas en esa columna |
| `SUM(col)` | Suma los valores |
| `AVG(col)` | Promedio |
| `MIN(col)` | Valor mínimo |
| `MAX(col)` | Valor máximo |

```sql
-- Número de cursos del depto de Sistemas
SELECT COUNT(*) FROM Curso WHERE depto = 'Sistemas';

-- Costo mínimo y máximo
SELECT MIN(costo), MAX(costo) FROM Curso;

-- Promedio y suma
SELECT AVG(costo), SUM(creditos)
FROM Curso WHERE depto = 'Ciencias';
```

---

### 10.2 GROUP BY

Agrupa filas con el mismo valor en una o más columnas.

```sql
SELECT cargo, COUNT(*) AS num_empleados, 12 * AVG(salario) AS salario_anual
FROM p_personal
GROUP BY cargo;
```

> Toda columna en el `SELECT` que no sea una función agregada **debe aparecer en el GROUP BY**.

---

### 10.3 HAVING

Filtra **grupos** (no filas individuales). Se usa junto con `GROUP BY`.

```sql
SELECT cargo,
       12 * AVG(salario) AS salario_anual,
       COUNT(*) AS num_empleados
FROM p_personal
GROUP BY cargo
HAVING COUNT(*) > 2;
```

**Diferencia WHERE vs HAVING:**
- `WHERE` filtra filas **antes** de agrupar.
- `HAVING` filtra grupos **después** de agrupar.

#### HAVING con subconsulta

```sql
SELECT id_departamento, AVG(salario)
FROM p_personal
GROUP BY id_departamento
HAVING AVG(salario) > (
    SELECT AVG(salario) FROM p_personal WHERE id_departamento = 3
);
```

---

## 11. Subconsultas

Una **subconsulta** es un `SELECT` embebido dentro de otra sentencia SQL.

### Reglas básicas

- Debe ir entre paréntesis.
- Aparece en el **lado derecho** del operador.
- La inner query se ejecuta **primero**.
- **No puede tener ORDER BY**.

### Subconsulta de un solo resultado

```sql
SELECT apellido, cargo, salario
FROM p_personal
WHERE salario < (SELECT AVG(salario) FROM p_personal);
```

### Subconsulta de múltiples resultados (IN)

```sql
SELECT apellido, nombre, cargo
FROM p_personal
WHERE id_departamento IN (
    SELECT id FROM p_departamento
    WHERE descripcion = 'Comercial' OR id_localidad = 2
);
```

### EXISTS

Verifica si la subconsulta retorna al menos una fila.

```sql
SELECT id, nombre FROM p_personal A
WHERE EXISTS (
    SELECT 'X' FROM p_personal
    WHERE id_superior = A.id
);
```

### Operaciones de conjunto

```sql
-- UNION (elimina duplicados)
SELECT nombre, apellido FROM p_personal
UNION
SELECT nombre_cliente, apellido_razon FROM p_cliente;

-- UNION ALL (conserva duplicados)
SELECT nombre FROM tabla1
UNION ALL
SELECT nombre FROM tabla2;

-- INTERSECT (filas en ambas)
SELECT id_representante FROM p_cliente
INTERSECT
SELECT id FROM p_personal;

-- EXCEPT (resta — filas en la primera pero no en la segunda)
SELECT id FROM p_personal
EXCEPT
SELECT DISTINCT id_representante FROM p_cliente;
```

---

## 12. Funciones de cadena, fecha y otras funciones de un solo registro

### Funciones de cadena

```sql
-- Concatenación
SELECT 'Post' || 'greSQL';             -- PostgreSQL
SELECT 'Valor: ' || 42;               -- Valor: 42

-- Longitud
SELECT char_length('jose');            -- 4
SELECT bit_length('jose');             -- 32

-- Mayúsculas / minúsculas
SELECT upper('tom');                   -- TOM
SELECT lower('TOM');                   -- tom

-- Substring
SELECT substring('PostgreSQL' from 1 for 4);  -- Post

-- Posición
SELECT position('om' in 'Thomas');    -- 3

-- Reemplazar
SELECT overlay('Txxxxas' placing 'hom' from 2 for 4);  -- Thomas
```

### Funciones de fecha y hora

```sql
SELECT CURRENT_DATE;                -- Fecha actual
SELECT CURRENT_TIMESTAMP;          -- Fecha y hora actuales
SELECT NOW();                       -- Equivalente a CURRENT_TIMESTAMP

-- Aritmética con fechas
SELECT date '2001-09-28' + integer '7';           -- 2001-10-05
SELECT date '2001-10-01' - date '2001-09-28';     -- 3 (días)
SELECT date '2001-09-28' + interval '1 hour';     -- 2001-09-28 01:00:00

-- Referencia: https://www.postgresql.org/docs/current/functions-datetime.html
```

---

## 13. Índices

Un índice es un objeto de base de datos que ayuda al servidor a **localizar datos más rápidamente**.

### Tipos de índices en PostgreSQL

| Tipo | Descripción |
|---|---|
| **Primario** | Se crea automáticamente con `PRIMARY KEY`. Valores únicos, no nulos. |
| **Común** | Con `CREATE INDEX`. Acepta duplicados y nulos. |
| **Único** | Con `CREATE UNIQUE INDEX`. No permite duplicados, sí nulos. |
| **Compuesto** | Basado en dos o más columnas. |
| **Clustered** | Los datos se ordenan físicamente según el índice. |

### Crear índices

```sql
-- Índice simple
CREATE INDEX idx_personal_cargo
ON p_personal (cargo);

-- Índice único
CREATE UNIQUE INDEX title_idx ON films (title);

-- Índice compuesto
CREATE INDEX idx_authors_nombre
ON authors (au_lname, au_fname);
```

### Borrar índice

```sql
DROP INDEX nombre_tabla.nombre_indice;
-- Ejemplo:
DROP INDEX titles.idx_c_titles_1;
```

### Cuándo usar índices

- Columnas que aparecen frecuentemente en `WHERE`.
- Columnas que participan en `JOIN`.
- Columnas con alta cardinalidad (muchos valores distintos).
- **No** es útil en tablas muy pequeñas o columnas con pocos valores distintos.

---

## 14. Ejercicios de práctica

### Ejercicio 1 — Creación de esquema

Dado el siguiente modelo:

```
ALUMNOS (id, nombre) --- M:N --- MATERIAS (id, nombre)
                             |
                           CURSA (id_alumno, id_materia, calificacion)
```

1. Crea una base de datos con tu nombre de usuario.
2. Crea las tablas `alumno`, `materia` y `cursa` con sus llaves primarias nombradas.
3. Agrega llaves foráneas en la tabla `cursa`.

```sql
CREATE DATABASE mi_usuario;
\c mi_usuario

CREATE TABLE alumno (
    id     SERIAL,
    nombre VARCHAR(60) NOT NULL,
    CONSTRAINT alumno_pk PRIMARY KEY (id)
);

CREATE TABLE materia (
    id     SERIAL,
    nombre VARCHAR(60) NOT NULL,
    CONSTRAINT materia_pk PRIMARY KEY (id)
);

CREATE TABLE cursa (
    id_alumno   INTEGER NOT NULL,
    id_materia  INTEGER NOT NULL,
    calificacion NUMERIC(4,2),
    CONSTRAINT cursa_pk PRIMARY KEY (id_alumno, id_materia),
    CONSTRAINT cursa_alumno_fk FOREIGN KEY (id_alumno) REFERENCES alumno(id),
    CONSTRAINT cursa_materia_fk FOREIGN KEY (id_materia) REFERENCES materia(id)
);
```

---

### Ejercicio 2 — Manipulación de datos

Continuando con las tablas anteriores:

```sql
-- Insertar alumnos
INSERT INTO alumno (nombre) VALUES ('Ana López');
INSERT INTO alumno (nombre) VALUES ('Pedro Ramírez');
INSERT INTO alumno (nombre) VALUES ('María Hernández');
INSERT INTO alumno (nombre) VALUES ('Luis Martínez');

-- Insertar materias
INSERT INTO materia (nombre) VALUES ('Bases de Datos');
INSERT INTO materia (nombre) VALUES ('Cálculo');

-- Registrar inscripciones (sin calificación)
INSERT INTO cursa (id_alumno, id_materia) VALUES (1, 1);
INSERT INTO cursa (id_alumno, id_materia) VALUES (1, 2);
INSERT INTO cursa (id_alumno, id_materia) VALUES (2, 1);
INSERT INTO cursa (id_alumno, id_materia) VALUES (2, 2);
INSERT INTO cursa (id_alumno, id_materia) VALUES (3, 1);
INSERT INTO cursa (id_alumno, id_materia) VALUES (3, 2);
INSERT INTO cursa (id_alumno, id_materia) VALUES (4, 1);
INSERT INTO cursa (id_alumno, id_materia) VALUES (4, 2);

-- Actualizar calificaciones
UPDATE cursa SET calificacion = 9.5 WHERE id_alumno = 1 AND id_materia = 1;
UPDATE cursa SET calificacion = 7.0 WHERE id_alumno = 1 AND id_materia = 2;
UPDATE cursa SET calificacion = 8.0 WHERE id_alumno = 2 AND id_materia = 1;
UPDATE cursa SET calificacion = 6.0 WHERE id_alumno = 2 AND id_materia = 2;
UPDATE cursa SET calificacion = 9.0 WHERE id_alumno = 3 AND id_materia = 1;
UPDATE cursa SET calificacion = 8.5 WHERE id_alumno = 3 AND id_materia = 2;
UPDATE cursa SET calificacion = 5.5 WHERE id_alumno = 4 AND id_materia = 1;
UPDATE cursa SET calificacion = 4.0 WHERE id_alumno = 4 AND id_materia = 2;

-- Eliminar el registro del alumno con calificación más baja
DELETE FROM cursa
WHERE (id_alumno, id_materia) = (
    SELECT id_alumno, id_materia FROM cursa
    ORDER BY calificacion ASC
    LIMIT 1
);
```

---

### Ejercicio 3 — Consultas

```sql
-- 1. Todos los alumnos con sus materias y calificaciones
SELECT a.nombre AS alumno, m.nombre AS materia, c.calificacion
FROM alumno a
JOIN cursa c ON a.id = c.id_alumno
JOIN materia m ON m.id = c.id_materia
ORDER BY a.nombre, m.nombre;

-- 2. Promedio de calificación por alumno
SELECT a.nombre, AVG(c.calificacion) AS promedio
FROM alumno a
JOIN cursa c ON a.id = c.id_alumno
GROUP BY a.nombre
ORDER BY promedio DESC;

-- 3. Alumnos con promedio mayor al promedio general
SELECT a.nombre, AVG(c.calificacion) AS promedio
FROM alumno a
JOIN cursa c ON a.id = c.id_alumno
GROUP BY a.nombre
HAVING AVG(c.calificacion) > (SELECT AVG(calificacion) FROM cursa);

-- 4. Materias con más de 2 alumnos inscritos
SELECT m.nombre, COUNT(*) AS num_alumnos
FROM materia m
JOIN cursa c ON m.id = c.id_materia
GROUP BY m.nombre
HAVING COUNT(*) > 2;
```

---

## 15. Apéndice: Conectar PostgreSQL con Python

Hay dos enfoques principales para conectar Python con PostgreSQL:

| Biblioteca | Nivel | Mejor para |
|---|---|---|
| `psycopg2` | Bajo nivel (SQL directo) | Control total, scripts de administración |
| `SQLAlchemy` | Alto nivel (ORM + SQL) | Aplicaciones, proyectos con modelos de datos |
| `pandas` + cualquiera | Análisis de datos | Data science, exploración rápida |

---

### 15.1 Instalación

```bash
pip install psycopg2-binary   # driver directo
pip install sqlalchemy        # ORM
pip install pandas            # análisis de datos
```

---

### 15.2 Conexión con `psycopg2`

```python
import psycopg2

# Conectarse
conn = psycopg2.connect(
    host     = "localhost",
    port     = 5432,
    database = "mi_bd",
    user     = "mi_usuario",
    password = "mi_contraseña"
)

# Crear un cursor para ejecutar SQL
cursor = conn.cursor()

print("Conexión exitosa:", conn.status)
```

---

### 15.3 CREATE, INSERT, UPDATE, DELETE con psycopg2

```python
# Crear tabla
cursor.execute("""
    CREATE TABLE IF NOT EXISTS productos (
        id      SERIAL PRIMARY KEY,
        nombre  VARCHAR(100) NOT NULL,
        precio  NUMERIC(10, 2),
        stock   INTEGER DEFAULT 0
    )
""")
conn.commit()

# Insertar un registro
cursor.execute(
    "INSERT INTO productos (nombre, precio, stock) VALUES (%s, %s, %s)",
    ("Laptop", 15999.99, 10)
)
conn.commit()

# Insertar múltiples registros a la vez (más eficiente)
datos = [
    ("Mouse", 299.00, 50),
    ("Teclado", 599.00, 30),
    ("Monitor", 5499.00, 15),
]
cursor.executemany(
    "INSERT INTO productos (nombre, precio, stock) VALUES (%s, %s, %s)",
    datos
)
conn.commit()

# Actualizar
cursor.execute(
    "UPDATE productos SET precio = %s WHERE nombre = %s",
    (14999.99, "Laptop")
)
conn.commit()

# Eliminar
cursor.execute("DELETE FROM productos WHERE stock = 0")
conn.commit()
```

> ⚠️ **Siempre usa `%s` como placeholder** (nunca f-strings con valores de usuario) para evitar inyección SQL.

---

### 15.4 Consultas SELECT con psycopg2

```python
# fetchone — un solo resultado
cursor.execute("SELECT * FROM productos WHERE nombre = %s", ("Laptop",))
fila = cursor.fetchone()
print(fila)   # (1, 'Laptop', 14999.99, 10)

# fetchall — todos los resultados
cursor.execute("SELECT * FROM productos ORDER BY precio DESC")
filas = cursor.fetchall()
for fila in filas:
    print(fila)

# fetchmany — los primeros N resultados
cursor.execute("SELECT nombre, precio FROM productos")
primeros_dos = cursor.fetchmany(2)

# Obtener nombres de columnas
nombres_columnas = [desc[0] for desc in cursor.description]
print(nombres_columnas)   # ['nombre', 'precio']
```

---

### 15.5 Manejo de errores y context managers

```python
import psycopg2

try:
    with psycopg2.connect(
        host="localhost", database="mi_bd",
        user="mi_usuario", password="mi_contraseña"
    ) as conn:
        with conn.cursor() as cursor:
            cursor.execute("SELECT COUNT(*) FROM productos")
            total = cursor.fetchone()[0]
            print(f"Total de productos: {total}")
        # conn.commit() se llama automáticamente al salir del 'with'
except psycopg2.OperationalError as e:
    print(f"Error de conexión: {e}")
except psycopg2.DatabaseError as e:
    print(f"Error de base de datos: {e}")
    conn.rollback()
```

---

### 15.6 Conexión con SQLAlchemy

```python
from sqlalchemy import create_engine, text

# URL de conexión: dialect+driver://user:password@host:port/database
engine = create_engine(
    "postgresql+psycopg2://mi_usuario:mi_contraseña@localhost:5432/mi_bd",
    echo=True   # muestra el SQL generado en consola
)

# Ejecutar SQL con SQLAlchemy Core
with engine.connect() as conn:
    result = conn.execute(text("SELECT * FROM productos"))
    for row in result:
        print(row)
```

---

### 15.7 Pandas + PostgreSQL (ideal para análisis)

```python
import pandas as pd
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql+psycopg2://mi_usuario:mi_contraseña@localhost:5432/mi_bd"
)

# Leer tabla completa como DataFrame
df = pd.read_sql_table("productos", con=engine)
print(df.head())

# Leer con query personalizada
df = pd.read_sql_query(
    "SELECT nombre, precio FROM productos WHERE precio > 500 ORDER BY precio DESC",
    con=engine
)
print(df)

# Estadísticas rápidas
print(df.describe())
print(df["precio"].mean())

# Guardar DataFrame de vuelta en la BD
df_nuevo = pd.DataFrame({
    "nombre": ["Audífonos", "Webcam"],
    "precio": [899.00, 449.00],
    "stock":  [25, 40]
})
df_nuevo.to_sql("productos", con=engine, if_exists="append", index=False)
```

---

### 15.8 Patrón completo recomendado para proyectos

```python
import psycopg2
from psycopg2.extras import RealDictCursor
import os

# Configuración desde variables de entorno (buena práctica)
DB_CONFIG = {
    "host":     os.getenv("DB_HOST", "localhost"),
    "port":     int(os.getenv("DB_PORT", 5432)),
    "database": os.getenv("DB_NAME", "mi_bd"),
    "user":     os.getenv("DB_USER", "mi_usuario"),
    "password": os.getenv("DB_PASS", "mi_contraseña"),
}

def get_connection():
    """Retorna una nueva conexión a la base de datos."""
    return psycopg2.connect(**DB_CONFIG)

def fetch_all(query: str, params: tuple = ()) -> list[dict]:
    """Ejecuta un SELECT y retorna lista de dicts."""
    with get_connection() as conn:
        with conn.cursor(cursor_factory=RealDictCursor) as cur:
            cur.execute(query, params)
            return cur.fetchall()

def execute(query: str, params: tuple = ()) -> None:
    """Ejecuta INSERT/UPDATE/DELETE con commit automático."""
    with get_connection() as conn:
        with conn.cursor() as cur:
            cur.execute(query, params)
        conn.commit()

# --- Uso ---
productos = fetch_all(
    "SELECT * FROM productos WHERE precio > %s", (500,)
)
for p in productos:
    print(p["nombre"], p["precio"])

execute(
    "INSERT INTO productos (nombre, precio, stock) VALUES (%s, %s, %s)",
    ("Hub USB", 199.00, 20)
)
```

> `RealDictCursor` hace que cada fila regrese como un diccionario `{"columna": valor}` en lugar de tupla, lo cual es mucho más legible.

---

*Guía elaborada a partir del material de la Dra. María del Pilar Ángeles — IIMAS, UNAM.*
