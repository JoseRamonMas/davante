# Ejercicios de clase: Tratamiento de datos, diccionario, XML/JSON y optimización (Tema 12)

---

## Parte 1: Preparación del entorno

> **Importante:** Ejecuta este script completo al inicio y vuelve a lanzarlo para reiniciar los datos si realizas borrados o modificaciones masivas entre bloques.

```sql
-- ============================================================
-- BORRADO DE OBJETOS PREVIOS
-- ============================================================
DROP MATERIALIZED VIEW MV_SALARIOS_DEPTO;
DROP TABLE SOFT_PERFILES_JSON     CASCADE CONSTRAINTS;
DROP TABLE SOFT_FICHAS_XML        CASCADE CONSTRAINTS;
DROP TABLE SOFT_EVALUACIONES      CASCADE CONSTRAINTS;
DROP TABLE SOFT_EMPLEADOS_HIST    CASCADE CONSTRAINTS;
DROP TABLE SOFT_ASIGNACIONES      CASCADE CONSTRAINTS;
DROP TABLE SOFT_EMPLEADOS         CASCADE CONSTRAINTS;
DROP TABLE SOFT_DEPARTAMENTOS     CASCADE CONSTRAINTS;
DROP TABLE SOFT_PROYECTOS         CASCADE CONSTRAINTS;
DROP TABLE SOFT_CLIENTES          CASCADE CONSTRAINTS;

-- ============================================================
-- CREACIÓN DE TABLAS PRINCIPALES
-- ============================================================

-- 1. DEPARTAMENTOS
CREATE TABLE SOFT_DEPARTAMENTOS (
    ID_DEP NUMBER(2)    PRIMARY KEY,
    NOMBRE VARCHAR2(30) NOT NULL,
    CIUDAD VARCHAR2(30)
);

-- 2. EMPLEADOS
CREATE TABLE SOFT_EMPLEADOS (
    ID_EMP     NUMBER(4)    PRIMARY KEY,
    NOMBRE     VARCHAR2(30) NOT NULL,
    APELLIDO   VARCHAR2(30),
    OFICIO     VARCHAR2(20),
    FECHA_ALTA DATE,
    SALARIO    NUMBER(7,2),
    COMISION   NUMBER(7,2),
    ID_DEP     NUMBER(2),
    CONSTRAINT FK_DEP FOREIGN KEY (ID_DEP) REFERENCES SOFT_DEPARTAMENTOS(ID_DEP)
);

-- 3. PROYECTOS
CREATE TABLE SOFT_PROYECTOS (
    COD_PROY     VARCHAR2(5)  PRIMARY KEY,
    NOMBRE_PROY  VARCHAR2(40),
    PRESUPUESTO  NUMBER(10,2),
    FECHA_INICIO DATE,
    FECHA_FIN    DATE,
    CIUDAD_PROY  VARCHAR2(30)
);

-- 4. CLIENTES
CREATE TABLE SOFT_CLIENTES (
    ID_CLIENTE     NUMBER(3)    PRIMARY KEY,
    NOMBRE_EMPRESA VARCHAR2(50),
    CONTACTO       VARCHAR2(50),
    TELEFONO       VARCHAR2(15),
    REGION         VARCHAR2(20)
);

-- 5. ASIGNACIONES
CREATE TABLE SOFT_ASIGNACIONES (
    ID_EMP   NUMBER(4)   REFERENCES SOFT_EMPLEADOS(ID_EMP),
    COD_PROY VARCHAR2(5) REFERENCES SOFT_PROYECTOS(COD_PROY),
    HORAS    NUMBER(4),
    CONSTRAINT PK_ASIG PRIMARY KEY (ID_EMP, COD_PROY)
);

-- ============================================================
-- TABLAS AUXILIARES PARA EL TEMA 12
-- ============================================================

-- 6. HISTÓRICO DE EMPLEADOS (para INSERT ... SELECT)
CREATE TABLE SOFT_EMPLEADOS_HIST (
    ID_EMP      NUMBER(4)    PRIMARY KEY,
    NOMBRE      VARCHAR2(30),
    APELLIDO    VARCHAR2(30),
    OFICIO      VARCHAR2(20),
    SALARIO     NUMBER(7,2),
    FECHA_BAJA  DATE
);

-- 7. EVALUACIONES (con ON DELETE CASCADE para pruebas de integridad)
CREATE TABLE SOFT_EVALUACIONES (
    ID_EVAL    NUMBER(4) PRIMARY KEY,
    ID_EMP     NUMBER(4),
    ANIO       NUMBER(4),
    PUNTUACION NUMBER(3,1),
    CONSTRAINT FK_EVAL_EMP FOREIGN KEY (ID_EMP)
        REFERENCES SOFT_EMPLEADOS(ID_EMP) ON DELETE CASCADE
);

-- 8. FICHAS TÉCNICAS DE PROYECTOS EN XML
CREATE TABLE SOFT_FICHAS_XML (
    ID_FICHA  NUMBER(3) PRIMARY KEY,
    COD_PROY  VARCHAR2(5) REFERENCES SOFT_PROYECTOS(COD_PROY),
    FICHA_XML XMLType
);

-- 9. PERFILES DE EMPLEADOS EN JSON
CREATE TABLE SOFT_PERFILES_JSON (
    ID_PERFIL  NUMBER(3) PRIMARY KEY,
    ID_EMP     NUMBER(4) REFERENCES SOFT_EMPLEADOS(ID_EMP),
    DATOS_JSON CLOB CHECK (DATOS_JSON IS JSON)
);

-- ============================================================
-- INSERCIONES INICIALES
-- ============================================================

INSERT INTO SOFT_DEPARTAMENTOS VALUES (10, 'DESARROLLO', 'MADRID');
INSERT INTO SOFT_DEPARTAMENTOS VALUES (20, 'SISTEMAS',   'BARCELONA');
INSERT INTO SOFT_DEPARTAMENTOS VALUES (30, 'VENTAS',     'SEVILLA');
INSERT INTO SOFT_DEPARTAMENTOS VALUES (40, 'RH',         'MADRID');

INSERT INTO SOFT_EMPLEADOS VALUES (1001,'JUAN',  'PEREZ',   'PROGRAMADOR',  TO_DATE('15/01/2020','DD/MM/YYYY'), 2200, NULL, 10);
INSERT INTO SOFT_EMPLEADOS VALUES (1002,'ANA',   'GARCIA',  'ANALISTA',     TO_DATE('01/03/2018','DD/MM/YYYY'), 3100, NULL, 10);
INSERT INTO SOFT_EMPLEADOS VALUES (1003,'LUIS',  'LOPEZ',   'VENDEDOR',     TO_DATE('10/02/2021','DD/MM/YYYY'), 1500,  400, 30);
INSERT INTO SOFT_EMPLEADOS VALUES (1004,'MARTA', 'SANCHEZ', 'DIRECTOR',     TO_DATE('05/09/2015','DD/MM/YYYY'), 4500, NULL, 10);
INSERT INTO SOFT_EMPLEADOS VALUES (1005,'PEDRO', 'RUIZ',    'VENDEDOR',     TO_DATE('20/11/2022','DD/MM/YYYY'), 1400,  200, 30);
INSERT INTO SOFT_EMPLEADOS VALUES (1006,'SOFIA', 'ALVAREZ', 'ADM_SISTEMAS', TO_DATE('12/12/2019','DD/MM/YYYY'), 2100, NULL, 20);
INSERT INTO SOFT_EMPLEADOS VALUES (1007,'CARLOS','MUNOZ',   'PROGRAMADOR',  TO_DATE('25/06/2023','DD/MM/YYYY'), 1900, NULL, 10);
INSERT INTO SOFT_EMPLEADOS VALUES (1008,'LAURA', 'GIL',     'BECARIO',      TO_DATE('01/01/2024','DD/MM/YYYY'),  800, NULL, 20);
INSERT INTO SOFT_EMPLEADOS VALUES (1009,'DAVID', 'MORA',    'CONSULTOR',    TO_DATE('10/10/2023','DD/MM/YYYY'), 2800, NULL, NULL);

INSERT INTO SOFT_PROYECTOS VALUES ('P01','MIGRACION CLOUD',     50000, TO_DATE('01/01/2023','DD/MM/YYYY'), TO_DATE('30/06/2023','DD/MM/YYYY'), 'MADRID');
INSERT INTO SOFT_PROYECTOS VALUES ('P02','APP MOVIL VENTAS',    25000, TO_DATE('15/03/2023','DD/MM/YYYY'), NULL,                               'SEVILLA');
INSERT INTO SOFT_PROYECTOS VALUES ('P03','WEB CORPORATIVA',     12000, TO_DATE('01/09/2023','DD/MM/YYYY'), TO_DATE('01/12/2023','DD/MM/YYYY'), 'BILBAO');
INSERT INTO SOFT_PROYECTOS VALUES ('P04','ERP INTERNO',        150000, TO_DATE('01/02/2020','DD/MM/YYYY'), NULL,                               'BARCELONA');
INSERT INTO SOFT_PROYECTOS VALUES ('P05','AUDITORIA SEGURIDAD',  8000, TO_DATE('10/01/2024','DD/MM/YYYY'), TO_DATE('20/01/2024','DD/MM/YYYY'), 'MADRID');

INSERT INTO SOFT_CLIENTES VALUES (1,'TECH SOLUTIONS SL','Juan M.',   '600111222','NORTE');
INSERT INTO SOFT_CLIENTES VALUES (2,'ALIMENTOS SUR',    'Maria T.',  '600333444','SUR');
INSERT INTO SOFT_CLIENTES VALUES (3,'BANCO CENTRAL',    'Roberto F.','911222333','CENTRO');

INSERT INTO SOFT_ASIGNACIONES VALUES (1001,'P01',120);
INSERT INTO SOFT_ASIGNACIONES VALUES (1001,'P04', 80);
INSERT INTO SOFT_ASIGNACIONES VALUES (1002,'P01',200);
INSERT INTO SOFT_ASIGNACIONES VALUES (1002,'P04',160);
INSERT INTO SOFT_ASIGNACIONES VALUES (1004,'P04', 40);
INSERT INTO SOFT_ASIGNACIONES VALUES (1006,'P04', 90);
INSERT INTO SOFT_ASIGNACIONES VALUES (1007,'P02',110);
INSERT INTO SOFT_ASIGNACIONES VALUES (1007,'P03', 75);
INSERT INTO SOFT_ASIGNACIONES VALUES (1003,'P02', 50);

INSERT INTO SOFT_EVALUACIONES VALUES (1, 1001, 2024, 8.5);
INSERT INTO SOFT_EVALUACIONES VALUES (2, 1002, 2024, 9.2);
INSERT INTO SOFT_EVALUACIONES VALUES (3, 1008, 2024, 7.0);

INSERT INTO SOFT_FICHAS_XML VALUES (
    1, 'P01',
    XMLType('<?xml version="1.0"?>
    <proyecto>
        <tecnologia>AWS Cloud</tecnologia>
        <prioridad>Alta</prioridad>
        <equipo_max>6</equipo_max>
    </proyecto>')
);

INSERT INTO SOFT_FICHAS_XML VALUES (
    2, 'P04',
    XMLType('<?xml version="1.0"?>
    <proyecto>
        <tecnologia>Oracle APEX</tecnologia>
        <prioridad>Critica</prioridad>
        <equipo_max>12</equipo_max>
    </proyecto>')
);

INSERT INTO SOFT_PERFILES_JSON VALUES (
    1, 1001,
    '{
        "perfil": {
            "nivel": "Senior",
            "remoto": true,
            "idiomas": ["Español", "Inglés"],
            "certificacion": {
                "titulo": "Oracle SQL Associate",
                "anio": 2023
            }
        }
    }'
);

INSERT INTO SOFT_PERFILES_JSON VALUES (
    2, 1002,
    '{
        "perfil": {
            "nivel": "Lead",
            "remoto": false,
            "idiomas": ["Español", "Inglés", "Francés"],
            "certificacion": {
                "titulo": "AWS Solutions Architect",
                "anio": 2024
            }
        }
    }'
);

COMMIT;
```

---

## Parte 2: Batería de ejercicios

### Bloque 1: Inserción de registros (`INSERT`)

*Objetivo: Añadir nuevos registros indicando todos los campos, solo un subconjunto o importando datos desde una consulta `SELECT`.*

**1. Inserción completa respetando el orden de columnas**
Inserta un nuevo departamento en `SOFT_DEPARTAMENTOS` con ID `50`, nombre `'CALIDAD'` y ciudad `'VALENCIA'`, sin especificar la lista de columnas en la cláusula `INSERT`.

<details>
<summary>Ver solución</summary>

```sql
INSERT INTO SOFT_DEPARTAMENTOS
VALUES (50, 'CALIDAD', 'VALENCIA');
```

</details>

---

**2. Inserción indicando columnas específicas (valores `NULL` implícitos)**
Da de alta un nuevo empleado en `SOFT_EMPLEADOS` indicando únicamente los campos `ID_EMP` (`1010`), `NOMBRE` (`'ELENA'`), `APELLIDO` (`'TORRES'`), `OFICIO` (`'PROGRAMADOR'`) y `SALARIO` (`2300`). Comprueba con un `SELECT` qué valor toman `FECHA_ALTA`, `COMISION` e `ID_DEP`.

<details>
<summary>Ver solución</summary>

```sql
INSERT INTO SOFT_EMPLEADOS (ID_EMP, NOMBRE, APELLIDO, OFICIO, SALARIO)
VALUES (1010, 'ELENA', 'TORRES', 'PROGRAMADOR', 2300);

SELECT * FROM SOFT_EMPLEADOS WHERE ID_EMP = 1010;
-- Los campos omitidos (FECHA_ALTA, COMISION, ID_DEP) toman automáticamente el valor NULL.
```

</details>

---

**3. Inserción masiva mediante subconsulta (`INSERT INTO ... SELECT`)**
Copia en la tabla `SOFT_EMPLEADOS_HIST` a todos los empleados de `SOFT_EMPLEADOS` cuyo oficio sea `'VENDEDOR'`, rellenando el campo `FECHA_BAJA` con la fecha actual del sistema (`SYSDATE`).

<details>
<summary>Ver solución</summary>

```sql
INSERT INTO SOFT_EMPLEADOS_HIST (ID_EMP, NOMBRE, APELLIDO, OFICIO, SALARIO, FECHA_BAJA)
SELECT ID_EMP, NOMBRE, APELLIDO, OFICIO, SALARIO, SYSDATE
FROM SOFT_EMPLEADOS
WHERE OFICIO = 'VENDEDOR';
```

</details>

---

### Bloque 2: Modificación de registros (`UPDATE`)

*Objetivo: Actualizar valores concretos de una tabla utilizando filtros simples, expresiones y subconsultas.*

**1. Modificación directa con filtro `WHERE`**
Actualiza el proyecto `'P02'` (`APP MOVIL VENTAS`) en `SOFT_PROYECTOS` para establecer su `FECHA_FIN` al `'15/05/2024'` e incrementar su `PRESUPUESTO` en `5000` euros.

<details>
<summary>Ver solución</summary>

```sql
UPDATE SOFT_PROYECTOS
SET FECHA_FIN   = TO_DATE('15/05/2024', 'DD/MM/YYYY'),
    PRESUPUESTO = PRESUPUESTO + 5000
WHERE COD_PROY = 'P02';
```

</details>

---

**2. Modificación usando funciones SQL**
Formatea el nombre y el apellido de todos los empleados del departamento `10` para que aparezcan con la primera letra en mayúscula y el resto en minúscula (función `INITCAP`).

<details>
<summary>Ver solución</summary>

```sql
UPDATE SOFT_EMPLEADOS
SET NOMBRE   = INITCAP(NOMBRE),
    APELLIDO = INITCAP(APELLIDO)
WHERE ID_DEP = 10;
```

</details>

---

**3. Modificación filtrando mediante subconsulta**
Sube el salario un `10%` a todos los empleados que trabajen en departamentos ubicados en `'MADRID'`.

<details>
<summary>Ver solución</summary>

```sql
UPDATE SOFT_EMPLEADOS
SET SALARIO = SALARIO * 1.10
WHERE ID_DEP IN (
    SELECT ID_DEP
    FROM SOFT_DEPARTAMENTOS
    WHERE CIUDAD = 'MADRID'
);
```

</details>

---

**4. Modificación asignando el resultado de una subconsulta en `SET`**
Iguala el salario y la comisión del empleado `1005` (`PEDRO RUIZ`) a los mismos valores que tiene actualmente el empleado `1003` (`LUIS LOPEZ`).

<details>
<summary>Ver solución</summary>

```sql
UPDATE SOFT_EMPLEADOS
SET SALARIO  = (SELECT SALARIO  FROM SOFT_EMPLEADOS WHERE ID_EMP = 1003),
    COMISION = (SELECT COMISION FROM SOFT_EMPLEADOS WHERE ID_EMP = 1003)
WHERE ID_EMP = 1005;
```

</details>

---

### Bloque 3: Eliminación de registros (`DELETE`)

*Objetivo: Eliminar registros específicos de una tabla mediante condiciones directas y subconsultas.*

**1. Eliminación con condición compuesta**
Elimina de `SOFT_PROYECTOS` los proyectos cuya ciudad sea `'MADRID'` y cuyo presupuesto sea inferior a `10000` euros.

<details>
<summary>Ver solución</summary>

```sql
DELETE FROM SOFT_PROYECTOS
WHERE CIUDAD_PROY = 'MADRID'
  AND PRESUPUESTO < 10000;
```

</details>

---

**2. Eliminación mediante subconsulta con `IN`**
Elimina de `SOFT_ASIGNACIONES` todas las asignaciones correspondientes a proyectos que ya estén finalizados (`FECHA_FIN IS NOT NULL`).

<details>
<summary>Ver solución</summary>

```sql
DELETE FROM SOFT_ASIGNACIONES
WHERE COD_PROY IN (
    SELECT COD_PROY
    FROM SOFT_PROYECTOS
    WHERE FECHA_FIN IS NOT NULL
);
```

</details>

---

**3. Eliminación de registros huérfanos mediante `NOT IN` / `NOT EXISTS`**
Elimina de `SOFT_DEPARTAMENTOS` aquellos departamentos que no tienen ningún empleado asignado. *Pista: cuidado con los `NULL` en `ID_DEP` si usas `NOT IN`.*

<details>
<summary>Ver solución</summary>

```sql
DELETE FROM SOFT_DEPARTAMENTOS d
WHERE NOT EXISTS (
    SELECT 1
    FROM SOFT_EMPLEADOS e
    WHERE e.ID_DEP = d.ID_DEP
);
-- Se eliminará únicamente el departamento 40 (RH), ya que el 10, 20 y 30 tienen empleados.
-- Nota: Si usáramos ID_DEP NOT IN (SELECT ID_DEP FROM SOFT_EMPLEADOS), el NULL del empleado 1009 haría que no se borrase ninguna fila.
```

</details>

---

### Bloque 4: Integridad referencial en DML

*Objetivo: Comprender cómo actúan las restricciones de clave primaria y clave foránea durante inserciones, modificaciones y borrados.*

**1. Violación de integridad en la inserción (`INSERT`)**
Intenta insertar un nuevo empleado con `ID_EMP = 1020`, `NOMBRE = 'MARCOS'` y asignado al departamento `ID_DEP = 99`. Observa el error que devuelve Oracle y explica por qué ocurre.

<details>
<summary>Ver solución</summary>

```sql
INSERT INTO SOFT_EMPLEADOS (ID_EMP, NOMBRE, ID_DEP)
VALUES (1020, 'MARCOS', 99);

-- Oracle devuelve: ORA-02291: restricción de integridad (FK_DEP) violada - clave principal no encontrada.
-- Motivo: El departamento 99 no existe en la tabla padre SOFT_DEPARTAMENTOS.
```

</details>

---

**2. Violación de integridad en la modificación (`UPDATE`)**
Intenta modificar el `ID_DEP` del departamento `10` (`DESARROLLO`) para cambiarlo al código `15` en `SOFT_DEPARTAMENTOS`. ¿Por qué lo impide el SGBD?

<details>
<summary>Ver solución</summary>

```sql
UPDATE SOFT_DEPARTAMENTOS
SET ID_DEP = 15
WHERE ID_DEP = 10;

-- Oracle devuelve: ORA-02292: restricción de integridad (FK_DEP) violada - registro secundario encontrado.
-- Motivo: Existen empleados en SOFT_EMPLEADOS que apuntan al ID_DEP = 10 y Oracle no permite dejar claves foráneas huérfanas.
```

</details>

---

**3. Comportamiento `RESTRICT` (por defecto) vs. `ON DELETE CASCADE`**
a) Intenta eliminar al empleado `1001` (`JUAN PEREZ`) de `SOFT_EMPLEADOS`. ¿Qué ocurre y qué tabla lo impide?

b) Ahora intenta eliminar al empleado `1008` (`LAURA GIL`), que no tiene asignaciones en `SOFT_ASIGNACIONES`, pero sí tiene una fila en `SOFT_EVALUACIONES` (definida con `ON DELETE CASCADE`). Comprueba qué sucede en `SOFT_EVALUACIONES` tras el borrado.

<details>
<summary>Ver solución</summary>

```sql
-- a) Falla porque SOFT_ASIGNACIONES referencia al empleado 1001 sin ON DELETE CASCADE (comportamiento RESTRICT/NO ACTION por defecto):
DELETE FROM SOFT_EMPLEADOS WHERE ID_EMP = 1001;
-- Error ORA-02292: registro secundario encontrado.

-- b) Funciona y borra en cascada su evaluación en SOFT_EVALUACIONES:
DELETE FROM SOFT_EMPLEADOS WHERE ID_EMP = 1008;
SELECT * FROM SOFT_EVALUACIONES WHERE ID_EMP = 1008; -- Devuelve 0 filas.
```

</details>

---

### Bloque 5: Consultas al diccionario de datos

*Objetivo: Obtener metadatos sobre las tablas y columnas almacenadas en la base de datos usando las vistas del sistema.*

**1. Consultar las tablas del usuario actual**
Escribe una consulta sobre el diccionario de datos para listar el nombre (`TABLE_NAME`) y el estado (`STATUS`) de todas tus tablas cuyo nombre empiece por `'SOFT_'`.

<details>
<summary>Ver solución</summary>

```sql
SELECT TABLE_NAME, STATUS
FROM USER_TABLES
WHERE TABLE_NAME LIKE 'SOFT_%'
ORDER BY TABLE_NAME;
```

</details>

---

**2. Consultar la estructura de columnas de una tabla**
Consulta la vista `USER_TAB_COLUMNS` para mostrar el nombre de columna (`COLUMN_NAME`), tipo de dato (`DATA_TYPE`), longitud (`DATA_LENGTH`) y si admite nulos (`NULLABLE`) de la tabla `'SOFT_EMPLEADOS'`.

<details>
<summary>Ver solución</summary>

```sql
SELECT COLUMN_NAME, DATA_TYPE, DATA_LENGTH, NULLABLE
FROM USER_TAB_COLUMNS
WHERE TABLE_NAME = 'SOFT_EMPLEADOS'
ORDER BY COLUMN_ID;
```

</details>

---

**3. Cruce entre tablas y columnas + diferencia entre prefijos del diccionario**
a) Realiza un `INNER JOIN` entre `USER_TABLES` y `USER_TAB_COLUMNS` para listar todas las columnas de tipo `'DATE'` de tus tablas que empiecen por `'SOFT_'`.

b) Explica brevemente qué diferencia existe entre consultar `USER_TABLES`, `ALL_TABLES` y `DBA_TABLES`.

<details>
<summary>Ver solución</summary>

```sql
-- a) Consulta combinada
SELECT t.TABLE_NAME, c.COLUMN_NAME, c.DATA_TYPE
FROM USER_TABLES t
INNER JOIN USER_TAB_COLUMNS c ON t.TABLE_NAME = c.TABLE_NAME
WHERE t.TABLE_NAME LIKE 'SOFT_%'
  AND c.DATA_TYPE = 'DATE'
ORDER BY t.TABLE_NAME;
```

* **b) Diferencia entre vistas del diccionario:**
  * `USER_TABLES`: muestra únicamente las tablas de las que es propietario el usuario conectado.
  * `ALL_TABLES`: muestra las tablas propias más aquellas de otros esquemas sobre las que el usuario tiene algún privilegio de acceso.
  * `DBA_TABLES`: muestra absolutamente todas las tablas de toda la base de datos (requiere rol o privilegios de administrador DBA).

</details>

---

### Bloque 6: Extensiones del lenguaje: XML y JSON

*Objetivo: Almacenar, filtrar y extraer información semiestructurada en formato XML y JSON dentro de Oracle.*

**1. Inserción de un documento XML (`XMLType`)**
Inserta en `SOFT_FICHAS_XML` la ficha `ID_FICHA = 3` asociada al proyecto `'P02'`, con el siguiente documento XML:
```xml
<?xml version="1.0"?>
<proyecto>
    <tecnologia>Flutter</tecnologia>
    <prioridad>Media</prioridad>
    <equipo_max>4</equipo_max>
</proyecto>
```

<details>
<summary>Ver solución</summary>

```sql
INSERT INTO SOFT_FICHAS_XML (ID_FICHA, COD_PROY, FICHA_XML)
VALUES (
    3,
    'P02',
    XMLType('<?xml version="1.0"?>
    <proyecto>
        <tecnologia>Flutter</tecnologia>
        <prioridad>Media</prioridad>
        <equipo_max>4</equipo_max>
    </proyecto>')
);
```

</details>

---

**2. Extracción y filtrado sobre columnas XML**
Consulta `SOFT_FICHAS_XML` para obtener el código de proyecto (`COD_PROY`) y el valor de la etiqueta `<tecnologia>` únicamente de aquellas fichas cuya `<prioridad>` sea `'Critica'`. Usa `XMLExists` en el `WHERE`.

<details>
<summary>Ver solución</summary>

```sql
-- Sintaxis vista en los apuntes (EXTRACTVALUE + XMLExists):
SELECT COD_PROY,
       EXTRACTVALUE(FICHA_XML, '/proyecto/tecnologia/text()') AS TECNOLOGIA
FROM SOFT_FICHAS_XML
WHERE XMLExists('/proyecto/prioridad[text()="Critica"]' PASSING FICHA_XML);

-- Alternativa moderna recomendada en Oracle (XMLCast + XMLQuery):
SELECT COD_PROY,
       XMLCast(XMLQuery('/proyecto/tecnologia/text()' PASSING FICHA_XML RETURNING CONTENT) AS VARCHAR2(40)) AS TECNOLOGIA
FROM SOFT_FICHAS_XML
WHERE XMLExists('/proyecto/prioridad[text()="Critica"]' PASSING FICHA_XML);
```

</details>

---

**3. Inserción en columna JSON**
Inserta en `SOFT_PERFILES_JSON` el perfil `ID_PERFIL = 3` para el empleado `1006` (`SOFIA ALVAREZ`) con el siguiente objeto JSON:
```json
{
    "perfil": {
        "nivel": "Senior",
        "remoto": true,
        "idiomas": ["Español", "Alemán"],
        "certificacion": {
            "titulo": "Linux LPIC-2",
            "anio": 2022
        }
    }
}
```

<details>
<summary>Ver solución</summary>

```sql
INSERT INTO SOFT_PERFILES_JSON (ID_PERFIL, ID_EMP, DATOS_JSON)
VALUES (
    3,
    1006,
    '{
        "perfil": {
            "nivel": "Senior",
            "remoto": true,
            "idiomas": ["Español", "Alemán"],
            "certificacion": {
                "titulo": "Linux LPIC-2",
                "anio": 2022
            }
        }
    }'
);
```

</details>

---

**4. Extracción y filtrado escalar con `JSON_VALUE`**
Muestra el `ID_EMP` y el título de la certificación (`$.perfil.certificacion.titulo`) de los empleados cuyo nivel (`$.perfil.nivel`) sea `'Senior'`.

<details>
<summary>Ver solución</summary>

```sql
SELECT ID_EMP,
       JSON_VALUE(DATOS_JSON, '$.perfil.certificacion.titulo') AS CERTIFICACION
FROM SOFT_PERFILES_JSON
WHERE JSON_VALUE(DATOS_JSON, '$.perfil.nivel') = 'Senior';
```

</details>

---

**5. Extracción de arrays/objetos (`JSON_QUERY`) y conversión tabular (`JSON_TABLE`)**
a) Muestra el `ID_EMP` junto con el array completo de idiomas (`$.perfil.idiomas`) usando `JSON_QUERY`.

b) Utiliza `JSON_TABLE` para proyectar como columnas relacionales normales el `ID_EMP`, el `NIVEL`, el `TITULO_CERT` y el `ANIO_CERT` de todos los perfiles.

<details>
<summary>Ver solución</summary>

```sql
-- a) Extraer fragmento/array JSON
SELECT ID_EMP,
       JSON_QUERY(DATOS_JSON, '$.perfil.idiomas') AS IDIOMAS
FROM SOFT_PERFILES_JSON;

-- b) Convertir JSON a filas y columnas SQL
SELECT p.ID_EMP, jt.NIVEL, jt.TITULO_CERT, jt.ANIO_CERT
FROM SOFT_PERFILES_JSON p,
     JSON_TABLE(
         p.DATOS_JSON, '$.perfil'
         COLUMNS (
             NIVEL       VARCHAR2(20) PATH '$.nivel',
             TITULO_CERT VARCHAR2(50) PATH '$.certificacion.titulo',
             ANIO_CERT   NUMBER(4)    PATH '$.certificacion.anio'
         )
     ) jt;
```

</details>

---

### Bloque 7: Herramientas de optimización: Vistas materializadas y variables enlazadas

#### Diferencia entre vistas normales (`VIEW`) y vistas materializadas (`MATERIALIZED VIEW`)

Aunque ambas se consultan de forma idéntica mediante `SELECT`, su funcionamiento interno y finalidad son distintos:

* **Vista normal (`CREATE VIEW`):** Es una **consulta almacenada** (tabla virtual) que **no ocupa espacio en disco** con datos propios. Cada vez que un usuario hace un `SELECT` sobre ella, el SGBD ejecuta en tiempo real la consulta subyacente contra las tablas base, devolviendo siempre datos 100 % actualizados. Su función principal es simplificar consultas, ocultar complejidad y restringir el acceso a ciertas columnas o filas.
* **Vista materializada (`CREATE MATERIALIZED VIEW`):** Es un **objeto físico que sí almacena en disco el resultado precalculado** de la consulta (como una "foto" o caché de los datos). Su objetivo es **optimizar el rendimiento** en consultas muy pesadas (con múltiples `JOIN` o agregaciones `GROUP BY` sobre grandes volúmenes de datos), evitando recalcularlas cada vez. A cambio, sus datos pueden quedar desactualizados si cambian las tablas originales, por lo que requieren un proceso de refresco (`REFRESH`) periódico o bajo demanda.

| Característica | Vista normal (`VIEW`) | Vista materializada (`MATERIALIZED VIEW`) |
| :--- | :--- | :--- |
| **Almacenamiento** | No guarda datos físicos (solo guarda la definición SQL). | Sí guarda físicamente los datos resultantes en disco. |
| **Actualización de datos** | Siempre en tiempo real (lee directamente de las tablas base). | Puede quedar desfasada hasta que se ejecute un refresco (`REFRESH`). |
| **Rendimiento en lectura** | Ejecuta toda la consulta subyacente en cada acceso. | Muy rápido en consultas complejas/agregadas (lee datos ya calculados). |
| **Uso principal** | Seguridad, abstracción y simplificación de código SQL. | Optimización de rendimiento y entornos de análisis/reporting. |

---

**1. Creación de una vista materializada**
Crea una vista materializada llamada `MV_SALARIOS_DEPTO` que almacene por cada departamento su `ID_DEP`, nombre del departamento, número de empleados y salario medio (`AVG(SALARIO)`).

<details>
<summary>Ver solución</summary>

```sql
CREATE MATERIALIZED VIEW MV_SALARIOS_DEPTO AS
SELECT d.ID_DEP,
       d.NOMBRE AS DEPARTAMENTO,
       COUNT(e.ID_EMP) AS NUM_EMPLEADOS,
       ROUND(NVL(AVG(e.SALARIO), 0), 2) AS SALARIO_MEDIO
FROM SOFT_DEPARTAMENTOS d
LEFT JOIN SOFT_EMPLEADOS e ON d.ID_DEP = e.ID_DEP
GROUP BY d.ID_DEP, d.NOMBRE;
```

</details>

---

**2. Comprobación de desfase y refresco de una vista materializada**
a) Consulta `MV_SALARIOS_DEPTO` y anota el salario medio del departamento `30` (`VENTAS`).

b) Sube `1000` euros el salario de los empleados del departamento `30` en `SOFT_EMPLEADOS` y haz `COMMIT`.

c) Vuelve a consultar `MV_SALARIOS_DEPTO`. ¿Ha cambiado el dato automáticamente?

d) Ejecuta el refresco manual de la vista materializada con `DBMS_MVIEW.REFRESH` y verifica que ahora sí refleja los nuevos salarios.

<details>
<summary>Ver solución</summary>

```sql
-- a) Consulta inicial
SELECT * FROM MV_SALARIOS_DEPTO WHERE ID_DEP = 30;

-- b) Modificación en la tabla base
UPDATE SOFT_EMPLEADOS
SET SALARIO = SALARIO + 1000
WHERE ID_DEP = 30;
COMMIT;

-- c) Sigue mostrando el valor antiguo (1450) porque la vista materializada guarda una copia física:
SELECT * FROM MV_SALARIOS_DEPTO WHERE ID_DEP = 30;

-- d) Refresco manual y comprobación (ahora muestra 2450):
BEGIN
    DBMS_MVIEW.REFRESH('MV_SALARIOS_DEPTO');
END;
/

SELECT * FROM MV_SALARIOS_DEPTO WHERE ID_DEP = 30;
```

</details>

---

**3. Uso de variables enlazadas (*Bind Variables*)**
Escribe una consulta sobre `SOFT_EMPLEADOS` que utilice dos variables enlazadas (`:dept_id` y `:salario_min`) para mostrar el `ID_EMP`, `NOMBRE`, `APELLIDO` y `SALARIO` de los empleados de un departamento concreto que cobren igual o más que el salario indicado. Explica qué ventaja aporta frente a escribir los valores literales directamente en el `WHERE`.

<details>
<summary>Ver solución</summary>

```sql
SELECT ID_EMP, NOMBRE, APELLIDO, SALARIO
FROM SOFT_EMPLEADOS
WHERE ID_DEP = :dept_id
  AND SALARIO >= :salario_min;
```

* **Ventaja para el optimizador:** Al usar variables enlazadas (`:dept_id`, `:salario_min`), si la consulta se ejecuta repetidas veces con distintos valores, Oracle la reconoce como la **misma sentencia SQL**. Esto permite reutilizar el plan de ejecución y el perfil SQL ya calculados en memoria (*hard parse* evitado), ahorrando tiempo de CPU y recursos.

</details>