# ADR 2: Elección del Framework para la Aplicación

## Fecha
2025-10-24

## Estado
Aceptado

## Contexto
Necesitamos elegir un **framework** para construir la **aplicación web de la biblioteca virtual**.  
El sistema tendrá una interfaz web para gestionar **libros, usuarios y préstamos**.  
Requerimos un framework que permita un **desarrollo rápido**, con **mantenibilidad** y **escalabilidad** a largo plazo.

## Requerimientos Principales
- Soporte para construir aplicaciones web bajo el patrón **MVC**
- Buena integración con la base de datos **PostgreSQL**
- Características de **seguridad** para autenticación de usuarios
- Capacidades para desarrollar **APIs RESTful**
- Escalabilidad y buen rendimiento
- Comunidad activa y soporte a largo plazo

## Decisión
Se utilizará **ASP.NET Core MVC** como framework para la aplicación de la biblioteca virtual.

## Alternativas Consideradas

### Alternativa 1: Node.js con Express
**Descripción**: Entorno de ejecución JavaScript junto con el framework web Express.js.

**Ventajas**:
- Un solo lenguaje para frontend y backend (JavaScript)
- Gran ecosistema de paquetes (npm)
- Buen rendimiento en operaciones de entrada/salida (I/O)
- Comunidad activa

**Desventajas**:
- Posibilidad de “callback hell” sin un manejo adecuado de asincronía
- Menor madurez para aplicaciones empresariales
- Problemas de tipado sin el uso de TypeScript
- Potenciales vulnerabilidades de seguridad si no se gestiona correctamente

**Razón de Descarte**:  
Aunque Node.js es una opción popular, **ASP.NET Core** ofrece **mejores características empresariales**, **tipado fuerte** e **integración más sólida** con la tecnología de base de datos seleccionada.

---

### Alternativa 2: Django (Python)
**Descripción**: Framework web de alto nivel para Python.

**Ventajas**:
- “Baterías incluidas” (muchas funcionalidades integradas)
- Fuertes características de seguridad
- Excelente ORM para operaciones con bases de datos
- Permite un desarrollo rápido

**Desventajas**:
- Rendimiento menor comparado con lenguajes compilados
- Menos adecuado para escenarios de alta concurrencia
- Ecosistema de Python menos maduro para aplicaciones web a gran escala
- Despliegue más complejo

**Razón de Descarte**:  
**ASP.NET Core** ofrece **mejor rendimiento y escalabilidad** para el crecimiento del sistema de biblioteca virtual, además de un **tipado más fuerte** y **mejor soporte empresarial**.

---

### Alternativa 3: Ruby on Rails
**Descripción**: Framework web full-stack para Ruby.

**Ventajas**:
- Enfoque de “convención sobre configuración”
- Rápido para prototipado y desarrollo
- Comunidad sólida y buen ecosistema de gems
- Ideal para aplicaciones CRUD

**Desventajas**:
- Limitaciones de rendimiento
- Menor escalabilidad en aplicaciones con alto tráfico
- Ecosistema de Ruby más pequeño que .NET
- Despliegue puede ser más complejo

**Razón de Descarte**:  
**ASP.NET Core** proporciona **mejor rendimiento**, **mayor escalabilidad** y **soporte empresarial más robusto** en comparación con Ruby on Rails, cumpliendo mejor los requisitos de la biblioteca virtual.
