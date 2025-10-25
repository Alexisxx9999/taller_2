## 📚 Biblioteca Virtual

Un **sistema integral de gestión de bibliotecas basado en web** construido con **ASP.NET Core MVC**, diseñado para administrar libros, usuarios y préstamos de manera eficiente.

***

## 🏗️ Resumen de la Arquitectura

Este sistema sigue los principios de la **Arquitectura Limpia** (Clean Architecture) con un enfoque en capas:

- **Capa de Presentación**: Interfaz web ASP.NET Core MVC y APIs RESTful
- **Capa de Lógica de Negocio**: Servicios de dominio y reglas de negocio
- **Capa de Acceso a Datos**: Patrón Repositorio con Entity Framework Core
- **Capa de Infraestructura**: Servicios externos (Correo Electrónico, Caché, Almacenamiento de Archivos)

### Diagramas del Sistema

- [Diagrama del Sistema C1](diagrams/C1-System-Diagram.md) - Arquitectura del sistema de alto nivel
- [Diagrama de Subsistemas C2](diagrams/C2-Subsystems-Diagram.md) - Desglose de subsistemas
- [Diagrama de Componentes C3](diagrams/C3-Components-Diagram.md) - Arquitectura detallada de componentes

***

## 🛠️ Pila Tecnológica

### Backend
- **Framework**: ASP.NET Core MVC 8.0
- **Base de Datos**: PostgreSQL
- **ORM**: Entity Framework Core
- **Autenticación**: ASP.NET Core Identity + JWT
- **Registro (Logging)**: Serilog + Application Insights
- **Caché**: Redis (opcional)

### Despliegue
- **Contenerización**: Docker
- **Plataforma en la Nube**: Azure App Service
- **CI/CD**: Azure DevOps Pipelines
- **Estrategia**: Despliegue Azul-Verde (Blue-Green Deployment)

### Servicios Externos
- **Almacenamiento de Archivos**: Azure Blob Storage
- **Correo Electrónico**: Servidor SMTP
- **Monitorización**: Application Insights

***

## ✨ Características

### 👥 Gestión de Usuarios
- Registro y autenticación de usuarios
- Control de acceso basado en roles (Miembro, Bibliotecario, Administrador)
- Gestión de perfiles
- Seguimiento de actividad

### 📚 Gestión de Libros
- Catálogo completo de libros
- Búsqueda y filtrado avanzados
- Gestión de inventario
- Sistema de categorías y etiquetas

### 🔄 Gestión de Préstamos
- Creación y seguimiento de préstamos
- Gestión de fechas de vencimiento
- Cálculo de multas
- Procesamiento de devoluciones

### 📊 Informes y Analíticas
- Estadísticas de uso
- Analíticas de libros populares
- Informes de historial de préstamos
- Métricas de rendimiento del sistema

### 🔐 Características de Seguridad
- Autenticación basada en **JWT**
- Autorización basada en roles
- Endpoints de API seguros
- Registro de auditoría (**Audit logging**)

***

## 🚀 Primeros Pasos

### Requisitos Previos
- .NET 8.0 SDK
- PostgreSQL 15+
-