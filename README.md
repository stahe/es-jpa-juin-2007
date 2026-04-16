# JPA: Introducción e implementación

🔗 **Curso relacionado:**
[https://stahe.github.io/es-jpa-juin-2007/](https://stahe.github.io/es-jpa-juin-2007/)

---

## Resumen

Este documento ofrece una introducción a los conceptos fundamentales de la **persistencia de datos mediante la JPA (Java Persistence API)**.

Tras estudiar y experimentar con los ejemplos proporcionados, el lector dispondrá de los fundamentos necesarios para utilizar la JPA de forma independiente.

La JPA se introdujo con **Java 5 (JDK 1.5)** y forma parte de una arquitectura de software de múltiples capas.

---

## Arquitectura de múltiples capas

Este documento se basa en una arquitectura clásica de tres capas:

* **[ui]** — Interfaz de usuario (Swing, consola, web)
* **[business]** — Lógica de negocio
* **[DAO]** — Acceso a datos persistentes
* **[JDBC]** — Acceso a la base de datos de bajo nivel

El objetivo de JPA es estandarizar y simplificar la capa **DAO**.

---

## ORM y estandarización

Antes de JPA, soluciones como **Hibernate** o **Toplink** ofrecían mecanismos ORM (mapeo objeto-relacional).

JPA introduce una **especificación estándar**:

* La capa DAO se comunica con una **interfaz JPA**
* La implementación puede ser Hibernate, Toplink, etc.
* La lógica de negocio permanece independiente del proveedor ORM

---

## Temas tratados

Este documento trata los siguientes temas:

### 1️⃣ Mapeo relacional/objeto

Configuración mediante anotaciones de Java 5 para gestionar:

* Relaciones **uno a uno**
* Relaciones **uno a muchos**
* Relaciones **muchos a muchos**

---

### 2️⃣ Entorno Java SE

* Aplicaciones de consola de prueba
* Manipulación directa de la API JPA
* Introducción a los métodos clave (CRUD)
---
### 3️⃣ Arquitectura multicapa avanzada

Integración de:
* **Spring**
* **JBoss EJB3**

Uso de:

* Pools de conexiones
* Gestores de transacciones
* Inyección de dependencias
* POJO anotados

---

### 4️⃣ Ejemplo de aplicación web

El documento concluye con una aplicación web de tres capas que integra:

* Web
* Lógica de negocio
* DAO
* JPA
* Implementación ORM
* Spring Framework

---

## Objetivos de aprendizaje

Este material tiene como objetivo:

* Comprender el papel de JPA en una arquitectura empresarial
* Dominar el mapeo relacional/objeto
* Utilizar JPA en entornos SE y EE
* Comparar Spring y EJB3 para la gestión de servicios técnicos

---

## Destinatarios

Desarrolladores de Java que deseen:

* Comprender los fundamentos de la persistencia con JPA
* Estructurar adecuadamente una arquitectura de múltiples capas
* Prepararse para avanzar en sus habilidades hacia Java EE

---

## Autor

**Serge Tahé** – Junio de 2007

---
