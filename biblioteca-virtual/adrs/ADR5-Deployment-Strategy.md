# ADR 5: Estrategia de Despliegue

## Fecha
2025-10-24

## Estado
✅ **Aceptado**

## Contexto
Necesitamos establecer una estrategia de despliegue para el sistema de **Biblioteca Virtual** que garantice confiabilidad, escalabilidad y facilidad de mantenimiento.  
El sistema debe poder desplegarse en plataformas en la nube con **mínimo tiempo de inactividad** y mediante **procesos automatizados**.

## Requerimientos Principales
- Canal de despliegue automatizado (CI/CD)  
- Despliegues sin tiempo de inactividad (zero downtime)  
- Escalabilidad según la carga de usuarios  
- Solución de alojamiento rentable  
- Capacidad de rollback (reversión) sencilla  
- Integración de monitoreo y registro de eventos  
- Cumplimiento de normas de seguridad  

## Decisión
Se utilizarán **contenedores Docker** desplegados en **Azure App Service**, implementando una **estrategia de despliegue blue-green** mediante **pipelines CI/CD de Azure DevOps**.

Esta solución permite un flujo continuo de integración y despliegue, escalabilidad automática y la posibilidad de revertir versiones sin afectar la disponibilidad del sistema.

---

## Alternativas Consideradas

### 🟠 Alternativa 1: Despliegue Tradicional en IIS
**Descripción**: Despliegue directo en un servidor Windows con IIS.

**Ventajas**
- Control total sobre el entorno del servidor  
- Tecnología conocida para aplicaciones .NET  
- Buen rendimiento en entornos Windows  
- Acceso directo a los recursos del servidor  

**Desventajas**
- Alto costo de mantenimiento  
- Escalabilidad manual y compleja  
- No cuenta con CI/CD integrado  
- Costos elevados de infraestructura  
- Responsabilidad de aplicar parches de seguridad  

**Razón de Descarte**  
Las plataformas en la nube ofrecen mejor escalabilidad, automatización y menor carga operativa que la administración tradicional de servidores.

---

### 🟡 Alternativa 2: AWS Elastic Beanstalk
**Descripción**: Plataforma como Servicio (PaaS) ofrecida por Amazon Web Services.

**Ventajas**
- Plataforma gestionada con autoescalado  
- Buena integración con otros servicios de AWS  
- Opciones flexibles de despliegue  
- Funcionalidades empresariales sólidas  

**Desventajas**
- Modelo de precios complejo  
- Curva de aprendizaje pronunciada  
- Riesgo de dependencia del proveedor (vendor lock-in)  
- Costos más altos para aplicaciones pequeñas  

**Razón de Descarte**  
Azure ofrece mejor integración con el ecosistema .NET y precios más simples, adecuados para los requerimientos del sistema de Biblioteca Virtual.

---

### 🔵 Alternativa 3: Kubernetes Autogestionado
**Descripción**: Orquestación de contenedores mediante Kubernetes en infraestructura propia.

**Ventajas**
- Máxima flexibilidad y control  
- Enfoque independiente de proveedores  
- Alta escalabilidad y resiliencia  
- Ecosistema amplio de herramientas  

**Desventajas**
- Complejidad operativa elevada  
- Requiere personal con experiencia especializada  
- Costos altos de mantenimiento  
- Excesivo para una aplicación de tamaño medio  

**Razón de Descarte**  
Para el sistema de Biblioteca Virtual, los servicios de contenedores gestionados ofrecen un mejor equilibrio entre funcionalidades, simplicidad y costo operativo.

---

## Conclusión
La combinación de **Docker + Azure App Service + Azure DevOps** permitirá un proceso de despliegue ágil, seguro y automatizado, asegurando que el sistema de Biblioteca Virtual pueda crecer y mantenerse con eficiencia a largo plazo.
