## 1. Control de Versiones y Repositorio
* **Plataforma:** Utilizamos **GitHub** para alojar nuestro código fuente.
* **Flujo de trabajo (Branching Strategy):** Hemos optado por un modelo basado en ramas personales para evitar pisar nuestro trabajo:
  * `main`: Es nuestra rama principal. Aquí solo subimos código estable, revisado y completamente funcional.
  * `jose` / `sebastian`: Son nuestras ramas de desarrollo individuales. Cada uno trabaja sus tareas y módulos en su respectiva rama antes de integrarlos.
* **Integración:** Cuando terminamos una funcionalidad, realizamos una fusión (merge) desde nuestras ramas hacia `main`, asegurándonos de que todo funcione correctamente en conjunto.

## 2. Gestión de Dependencias y Entorno Local
* **Gestor de paquetes:** Usamos `npm` (Node Package Manager) para gestionar todas las librerías del proyecto.
* **Frontend:** Nuestro empaquetado y entorno de desarrollo en React y TypeScript es gestionado por **Vite**, lo que nos permite un desarrollo rápido.
* **Backend:** Para la ejecución en desarrollo usamos `tsx` y compilamos mediante `tsc` (TypeScript).
* **Variables de Entorno:** Manejamos nuestras credenciales (como las claves de conexión a Supabase) a través de archivos `.env` locales. Por seguridad, hemos configurado nuestro `.gitignore` para que estos archivos nunca se suban al repositorio público.

## 3. Estrategia de Despliegue e Infraestructura
* **Base de Datos y Autenticación:** Dependemos de **Supabase** (Backend-as-a-Service) para manejar nuestra base de datos PostgreSQL, la autenticación de usuarios y el almacenamiento.
* **Despliegue General (Railway):** Utilizaremos **Railway** para el despliegue de nuestro proyecto (mediante sus archivos de configuración específicos). Esta plataforma nos facilita conectar nuestro repositorio de GitHub y gestionar las variables de entorno necesarias tanto para el frontend como para el backend de manera unificada.

---