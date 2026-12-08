# BroxelLink Admin (`broxellink-admin`)

Portal web administrativo (SPA) desarrollado en **Angular 22** para la gestión centralizada de catálogos, menús de navegación, campañas de contenido y códigos de referenciación de **Broxel Link**, consumiendo directamente la API REST en Node.js / NeDB.

## Arquitectura y Stack Técnico

- **Framework:** Angular 22.2.3 (100% *Standalone Components*, sin `NgModules`).
- **Patrón de Carpetas:** Arquitectura **Feature-First** (`core/`, `shared/`, `features/`) con *Lazy Loading* por dominio de negocio (`auth`, `categories`, `campaigns`, `referrals`).
- **Gestión de Estado:** Reactividad nativa con **Angular Signals** (`signal`, `computed`, `input`, `output`).
- **Seguridad y Autenticación:** Autenticación basada en JWT con interceptor funcional (`authInterceptor`) para inyección automática de `Bearer` token, rotación de sesión mediante `refreshToken` ante respuestas `401 Unauthorized` y control de acceso por roles (`authGuard`, `roleGuard` con rol `ADMIN`).
- **Estilos:** SCSS alineado al **Design System Broxel V3**.

---

## Development server

To start a local development server, run:

```bash
ng serve