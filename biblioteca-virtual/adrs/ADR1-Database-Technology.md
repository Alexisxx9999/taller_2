# ADR 1: Decisión sobre la Tecnología de Base de Datos

## Fecha
2025-10-24

## Estado
Aceptado

## Contexto
Estamos construyendo un sistema de **biblioteca virtual** que necesita gestionar **libros, usuarios y préstamos**.  
El sistema requiere un **almacenamiento de datos confiable**, **consultas eficientes** y **escalabilidad** para un crecimiento futuro.  
Necesitamos elegir una tecnología de base de datos que **admita estructuras de datos relacionales** y **transacciones ACID**.

## Requerimientos Principales
- Soporte para datos relacionales (libros, usuarios y préstamos con relaciones entre ellos)
- Transacciones ACID para la gestión de préstamos
- Escalabilidad para colecciones de biblioteca en crecimiento
- Integridad y consistencia de los datos
- Buen rendimiento en operaciones frecuentes de lectura/escritura

## Decisión
Se utilizará **PostgreSQL** como la tecnología de base de datos para el sistema de biblioteca virtual.

## Alternativas Consideradas

### Alternativa 1: MySQL
**Descripción**: Sistema de gestión de bases de datos relacional de código abierto.

**Ventajas**:
- Amplia adopción y madurez tecnológica
- Buen rendimiento para cargas de trabajo centradas en lectura
- Gran comunidad y documentación extensa
- Rentable (edición comunitaria gratuita)

**Desventajas**:
- Menos características avanzadas en comparación con PostgreSQL
- Posibles problemas de licencia con funciones empresariales
- Soporte más débil para consultas complejas y operaciones con JSON

**Razón de Descarte**:  
Aunque MySQL es una opción sólida, PostgreSQL ofrece un mejor soporte para **funciones avanzadas**, como el manejo de **JSON** y **consultas complejas**, que podrían ser necesarias para futuras mejoras del sistema.

---

### Alternativa 2: SQLite
**Descripción**: Base de datos relacional autocontenida y basada en archivos.

**Ventajas**:
- No requiere configuración de servidor
- Ligera y fácil de implementar
- Adecuada para aplicaciones de pequeña escala
- Cero configuración

**Desventajas**:
- No apta para acceso concurrente multiusuario
- Escalabilidad limitada
- Sin gestión de usuarios ni características de seguridad integradas
- Dificultad para manejar grandes volúmenes de datos

**Razón de Descarte**:  
El sistema de biblioteca virtual probablemente crecerá más allá de un entorno de usuario único y necesita **capacidades de acceso concurrente** que SQLite no puede ofrecer.

---

### Alternativa 3: MongoDB
**Descripción**: Base de datos NoSQL orientada a documentos.

**Ventajas**:
- Diseño de esquema flexible
- Buena para datos no estructurados
- Alta escalabilidad para grandes volúmenes de datos
- Escalamiento horizontal sencillo

**Desventajas**:
- No ofrece tra
