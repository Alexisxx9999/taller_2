# ADR 4: Enfoque de Diseño de la API

## Fecha
2025-10-24

## Estado
Aceptado

## Contexto
El sistema de **biblioteca virtual** necesita **APIs bien diseñadas** para gestionar **libros, usuarios y préstamos**.  
Es necesario definir un enfoque basado en **principios RESTful**, una **estrategia de versionado** y **formatos de respuesta estandarizados** que garanticen la **consistencia**, **mantenibilidad** y **facilidad de uso**.

## Requerimientos Principales
- Diseño de API consistente en todos los endpoints  
- Uso adecuado de códigos de estado HTTP y formatos de respuesta  
- Estrategia de versionado para futuras actualizaciones  
- Documentación clara y facilidad de descubrimiento  
- Soporte para filtrado, ordenamiento y paginación  
- Estandarización en el manejo de errores  

## Decisión
Se implementarán **APIs RESTful** con respuestas en **JSON**, siguiendo las convenciones de **ASP.NET Core Web API**, utilizando **versionado basado en URL** y documentación mediante **OpenAPI/Swagger**.

## Alternativas Consideradas

### Alternativa 1: API con GraphQL
**Descripción**: Lenguaje de consultas para APIs que permite a los clientes solicitar exactamente los datos que necesitan.

**Ventajas**:
- Obtención flexible de datos (el cliente recibe solo lo necesario)  
- Un único endpoint reduce el sobre/sub-fetching  
- Tipado fuerte mediante esquemas  
- Ideal para relaciones de datos complejas  

**Desventajas**:
- Curva de aprendizaje más pronunciada para los desarrolladores  
- Complejidad en el manejo de caché  
- Riesgo de consultas costosas (problema N+1)  
- Herramientas menos maduras en comparación con REST  

**Razón de Descarte**:  
Para un sistema de biblioteca virtual con operaciones CRUD relativamente simples, **REST** ofrece **mayor simplicidad**, **rendimiento** y **mejor soporte de herramientas**.

---

### Alternativa 2: API de Estilo RPC
**Descripción**: Enfoque basado en llamadas a procedimientos remotos con endpoints personalizados.

**Ventajas**:
- Mapeo directo con las operaciones de negocio  
- Puede ser más eficiente en casos de uso específicos  
- Flexibilidad en los formatos de solicitud y respuesta  
- Buen rendimiento en operaciones simples  

**Desventajas**:
- Menos estandarizado que REST  
- Difícil de descubrir sin documentación  
- Dificultad para aprovechar el caché HTTP  
- Patrones inconsistentes entre diferentes operaciones  

**Razón de Descarte**:  
**REST** ofrece **mejor estandarización**, **mayor compatibilidad con mecanismos de caché** y **mejor soporte en el ecosistema**, lo que lo hace más adecuado para una API mantenible.

---

### Alternativa 3: Servicios Web SOAP
**Descripción**: Protocolo basado en XML con contratos estrictos.

**Ventajas**:
- Tipado fuerte y contratos definidos  
- Características de seguridad integradas (WS-Security)  
- Mensajería confiable con acuses de recibo  
- Soporte empresarial robusto  

**Desventajas**:
- Cargas XML pesadas  
- Implementación y mantenimiento complejos  
- Bajo rendimiento en aplicaciones web  
- Soporte limitado en navegadores sin librerías adicionales  

**Razón de Descarte**:  
**SOAP** resulta **demasiado complejo** p
