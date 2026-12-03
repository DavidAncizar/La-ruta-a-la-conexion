# La ruta a la conexión

Experiencia web con seis juegos. La aplicación incluye registro e inicio de sesión, un panel para acceder a los retos, selección de personajes y seguimiento del progreso.

## Tecnologías

- **React y TypeScript** para la interfaz y **React Router** para la navegación.
- **Vite** para el entorno de desarrollo y la compilación.
- **Supabase** para la autenticación y los datos que utiliza la aplicación.

## Ejecutar en local

1. Instala Node.js y npm. Desde la raíz, ejecuta `npm ci`.
2. Crea un archivo `.env.local` con la URL del proyecto Supabase y su clave pública de cliente.

   ```dotenv
   VITE_SUPABASE_URL=https://tu-proyecto.supabase.co
   VITE_SUPABASE_ANON_KEY=tu-clave-publica
   ```

3. Ejecuta `npm run dev` y abre la dirección que muestra Vite.

El flujo completo necesita un proyecto Supabase con el esquema y la configuración de autenticación que espera el código. La configuración del cliente está en [`src/lib/supabaseClient.ts`](src/lib/supabaseClient.ts).

`npm run build` compila TypeScript y genera la aplicación para distribución. `npm run preview` sirve esa compilación en local.

## Estructura

- [`src/pages/game/`](src/pages/game) contiene los juegos y sus componentes.
- [`src/context/`](src/context) contiene el contexto de autenticación.
- [`src/lib/`](src/lib) reúne la configuración del cliente, el progreso y otras funciones compartidas.
- [`public/`](public) contiene los recursos estáticos.
