# ADR 6: Estrategia de Logging y Monitoreo

## Fecha
2025-10-24

## Estado
✅ **Aceptado**

## Contexto
El sistema de **Biblioteca Virtual** requiere una estrategia integral de **registro (logging)** y **monitoreo** para garantizar la confiabilidad, el rendimiento y la rápida resolución de incidencias.  
Se necesitan prácticas de **observabilidad** que permitan mantener la salud del sistema y una buena experiencia de usuario.

## Requerimientos Principales
- Registro estructurado de todos los eventos de la aplicación  
- Monitoreo del rendimiento y recopilación de métricas  
- Seguimiento de errores y generación de alertas  
- Monitoreo de la actividad del usuario por motivos de seguridad  
- Infraestructura de logging escalable  
- Integración con la plataforma de despliegue  
- Solución de monitoreo rentable y de bajo mantenimiento  

---

## Decisión
Se utilizará **Serilog** para el registro estructurado, **Application Insights** para el monitoreo y **Azure Log Analytics** para la agregación y análisis de logs.  

Esta combinación ofrece visibilidad en tiempo real del comportamiento de la aplicación, métricas clave de rendimiento y capacidad de rastrear errores de forma centralizada e integrada con Azure.

---

## Alternativas Consideradas

### 🟠 Alternativa 1: Logging nativo de .NET con almacenamiento en archivos
**Descripción**: Uso de `Microsoft.Extensions.Logging` con almacenamiento local (archivo o base de datos).

**Ventajas**
- Implementación simple, sin dependencias externas  
- Control total sobre el formato y almacenamiento de logs  
- Sin costos adicionales para registro básico  
- Adecuado para entornos de desarrollo  

**Desventajas**
- Sin gestión centralizada de logs  
- Difícil de escalar en múltiples instancias  
- Capacidades limitadas de análisis y monitoreo  
- Requiere mantenimiento manual (rotación de logs, limpieza, etc.)  

**Razón de Descarte**  
Para un entorno de producción, la **centralización y automatización del monitoreo** son esenciales para mantener la confiabilidad y el rendimiento del sistema.

---

### 🟡 Alternativa 2: Stack ELK (Elasticsearch, Logstash, Kibana)
**Descripción**: Conjunto open source para registro y monitoreo de logs.

**Ventajas**
- Altamente personalizable y flexible  
- Potentes capacidades de búsqueda y visualización  
- Comunidad activa y soporte open source  
- Ideal para análisis complejos de logs  

**Desventajas**
- Alta complejidad operativa  
- Requiere infraestructura dedicada  
- Curva de aprendizaje pronunciada  
- Consume muchos recursos para aplicaciones medianas  

**Razón de Descarte**  
**Application Insights** ofrece una mejor integración con el ecosistema **Azure** y una gestión mucho más sencilla para aplicaciones .NET.

---

### 🔵 Alternativa 3: Logging personalizado con base de datos
**Descripción**: Almacenamiento de logs directamente en la base de datos de la aplicación.

**Ventajas**
- Integración sencilla con la base de datos existente  
- Los registros se encuentran junto a los datos de la aplicación  
- Cumplimiento ACID para integridad de los registros  
- Consultas simples mediante SQL  

**Desventajas**
- Impacto en el rendimiento de la base de datos principal  
- El alto volumen de logs puede degradar el sistema  
- Escalabilidad limitada  
- Mezcla de datos operativos con logs  

**Razón de Des**
