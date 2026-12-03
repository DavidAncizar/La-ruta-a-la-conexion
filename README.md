# La ruta a la conexión

Proyecto personal de gamificación educativa. La experiencia reúne seis juegos con selección de personajes, un panel de retos y seguimiento del progreso.

## Arquitectura · Backend as a Service (BaaS)

La aplicación se ejecuta en el navegador y se comunica con **Supabase** mediante su SDK de JavaScript. Supabase proporciona los servicios de autenticación y datos que consume el frontend.

```mermaid
flowchart LR
    U["Estudiante o administrador"] --> F["Aplicación web · React y TypeScript"]
    F --> S["Supabase · BaaS"]
    S --> A["Supabase Auth"]
    S --> D["PostgreSQL · perfiles, juegos y progreso"]
```

- **Frontend.** React y TypeScript implementan la interfaz y los juegos. React Router organiza las rutas y Vite compila la aplicación.
- **Sesión y perfiles.** Supabase Auth gestiona la identidad. El [contexto de autenticación](src/context/AuthContext.tsx) consulta el perfil asociado a la sesión y lo comparte con la interfaz.
- **Progreso.** El frontend usa los juegos y los registros de progreso para calcular qué niveles y mundos se muestran como desbloqueados. Las reglas están reunidas en [`src/lib/progression.ts`](src/lib/progression.ts).
- **Administración.** El [panel administrativo](src/pages/admin/AdminPage.tsx) consulta perfiles y progreso. Para operaciones como eliminar estudiantes, invoca funciones de base de datos mediante Supabase RPC.

## Estructura

| Ruta | Contenido |
| --- | --- |
| [`src/pages/game/`](src/pages/game) | Juegos y sus componentes. |
| [`src/routes/`](src/routes) | Navegación y acceso a rutas protegidas. |
| [`src/context/`](src/context) | Estado compartido de autenticación. |
| [`src/lib/`](src/lib) | Cliente de Supabase, reglas de progreso y utilidades. |
| [`public/`](public) | Recursos estáticos. |

## Uso del proyecto

Este repositorio público presenta un proyecto personal. Para reutilizar o redistribuir el código o los recursos, consulta primero con el autor.
