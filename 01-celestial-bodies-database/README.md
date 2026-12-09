# Proyecto 1 - Celestial Bodies Database

Este es mi primer proyecto de bases de datos relacionales realizado como parte del curso de **FreeCodeCamp**.

## Descripción

El proyecto consiste en diseñar y construir desde cero una base de datos en **PostgreSQL** llamada `universe` que modela diferentes cuerpos celestes del universo.

La base de datos organiza la jerarquía astronómica relacionando galaxias, estrellas, planetas y lunas mediante llaves primarias y foráneas, además de incluir una tabla adicional para cometas y aplicar restricciones de integridad de datos.

## Tablas

La base de datos `universe` contiene las siguientes tablas:

* `galaxy` → Almacena información de galaxias (tipo, edad en millones de años, distancia desde la Tierra y descripción).
* `star` → Registra estrellas vinculadas a una galaxia (temperatura en Kelvin, edad, masa solar y esfericidad).
* `planet` → Contiene planetas asociados a una estrella (tipo de planeta, distancia, periodo orbital, presencia de vida y esfericidad).
* `moon` → Detalla las lunas enlazadas a un planeta (diámetro en km, año de descubrimiento, esfericidad y atmósfera).
* `comet` → Guarda datos sobre cometas (periodo orbital, longitud de cola y si es periódico).

Para reconstruir la base de datos en PostgreSQL desde el archivo `universe.sql`, se ejecuta:

```bash
psql -U postgres < universe.sql
```

## Lo que practiqué

En este proyecto practiqué algunos conceptos fundamentales de SQL y PostgreSQL, como:

* Creación y conexión a bases de datos con `psql`.
* Diseño de tablas con tipos de datos (`SERIAL`, `VARCHAR`, `INT`, `NUMERIC`, `TEXT` y `BOOLEAN`).
* Llaves primarias autoincrementables (`PRIMARY KEY`).
* Relaciones entre tablas mediante llaves foráneas (`FOREIGN KEY` / `REFERENCES`).
* Restricciones de datos (`NOT NULL` y `UNIQUE`).
* Inserción de múltiples registros con `INSERT INTO`.
* Exportación y respaldo de bases de datos usando `pg_dump`.

También aprendí cómo estructurar un modelo relacional respetando la integridad referencial entre entidades padre e hijo.

## Curso

Proyecto realizado mientras estoy aprendiendo Bases de Datos Relacionales con **FreeCodeCamp**.
