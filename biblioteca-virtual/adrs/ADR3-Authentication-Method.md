# ADR 3: Método de Autenticación para los Usuarios

## Fecha
2025-10-24

## Estado
Aceptado

## Contexto
El sistema de **biblioteca virtual** requiere una **autenticación segura de usuarios** para proteger los datos personales y garantizar que solo los usuarios autorizados puedan acceder y modificar los recursos de la biblioteca.  
Necesitamos implementar un método de autenticación que sea **seguro**, **fácil de usar** y **escalable**.

## Requerimientos Principales
- Autenticación y autorización de usuarios segura  
- Protección de los datos del usuario y de los recursos de la biblioteca  
- Experiencia de inicio de sesión amigable para el usuario  
- Escalabilidad para una base de usuarios en crecimiento  
- Integración con **ASP.NET Core Identity**  
- Soporte para **control de acceso basado en roles**

## Decisión
Se utilizará **ASP.NET Core Identity** junto con **JWT (JSON Web Tokens)** para la autenticación en el sistema de biblioteca virtual.

## Alternativas Consideradas

### Alternativa 1: Autenticación Básica
**Descripción**: Autenticación simple mediante nombre de usuario y contraseña enviada con cada solicitud.

**Ventajas**:
- Fácil de implementar  
- No requiere infraestructura adicional  
- Funciona con cualquier cliente HTTP  

**Desventajas**:
- Las credenciales se envían en cada solicitud (riesgo de seguridad)  
- No hay gestión de sesiones  
- Difícil implementar el cierre de sesión  
- Vulnerable a ataques de tipo “man-in-the-middle”  

**Razón de Descarte**:  
La autenticación básica carece de las características de seguridad moderna y gestión de sesiones necesarias para una aplicación web como la **biblioteca virtual**.

---

### Alternativa 2: Autenticación Basada en Sesiones
**Descripción**: Almacenamiento de sesiones en el servidor utilizando cookies.

**Ventajas**:
- Almacenamiento seguro del lado del servidor  
- Gestión automática de sesiones  
- Adecuado para aplicaciones web tradicionales  
- Funcionalidad de cierre de sesión integrada  

**Desventajas**:
- Requiere almacenamiento en el servidor (base de datos o Redis)  
- Problemas de escalabilidad por afinidad de servidor  
- Posible vulnerabilidad a ataques CSRF  
- Más complejo de implementar en aplicaciones centradas en API  

**Razón de Descarte**:  
Aunque la autenticación basada en sesiones funciona bien para aplicaciones web, **JWT** ofrece **mejor escalabilidad** y es **más adecuado para aplicaciones modernas** con posible consumo de **APIs**.

---

### Alternativa 3: OAuth 2.0 con Proveedores Externos
**Descripción**: Autenticación mediante proveedores externos como Google o Facebook.

**Ventajas**:
- No requiere gestión de contraseñas  
- Los usuarios no necesitan recordar otra contraseña  
- Aprovecha la seguridad de proveedores reconocidos  
- Integración sencilla con inicio de sesión social  

**Desventajas**:
- Dependencia de servicios de terceros  
- Posibles preocupaciones de privacidad al compartir datos de usuario  
- Menor control sobre el proceso de autenticación  
- No se adapta a todos los escenarios de usuario (por ejemplo, miembros internos de la biblioteca)  

**Razón de Descarte**:  
Para el sistema de **biblioteca virtual**, necesitamos **gestión directa de usuarios** y **control completo sobre la autenticación**, algo que **OAuth con proveedores externos** no ofrece de forma adecuada.
