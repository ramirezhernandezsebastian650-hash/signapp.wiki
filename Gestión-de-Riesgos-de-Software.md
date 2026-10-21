
A continuación, documentamos los riesgos técnicos y operativos que hemos identificado en nuestro proyecto, junto con los planes de mitigación que aplicaremos como equipo.

### Riesgo 1: Conflictos al fusionar código (Merge Conflicts)
* **Descripción:** Dado que trabajamos en ramas separadas (`jose` y `sebastian`), existe una alta probabilidad de que modifiquemos los mismos archivos al mismo tiempo, lo que generaría conflictos al intentar unir los cambios en `main`.
* **Impacto:** Medio (Retrasos en el desarrollo y posibles pérdidas de código).
* **Mitigación:** 
  * Nos comunicaremos constantemente para dividir claramente las tareas (ej. uno trabaja en ciertos componentes del frontend y otro en el backend).
  * Realizaremos *commits* pequeños y frecuentes.
  * Nos avisaremos antes de modificar archivos críticos compartidos, como los `package.json`.

### Riesgo 2: Dependencia de un servicio de terceros (Supabase)
* **Descripción:** Toda nuestra infraestructura de datos y usuarios depende de Supabase. Si el servicio experimenta caídas o cambia abruptamente sus políticas, nuestro proyecto se vería directamente afectado.
* **Impacto:** Alto.
* **Mitigación:** 
  * Al estar basado en PostgreSQL, nuestro esquema de base de datos es estándar y migrable en caso de emergencia.
  * Programaremos copias de seguridad de la base de datos periódicamente desde el panel de control de Supabase.

### Riesgo 3: Problemas de configuración en el Despliegue (Railway)
* **Descripción:** Es común que el código funcione perfectamente en nuestro entorno local (`localhost`), pero falle al desplegarse en Railway debido a errores de CORS o variables de entorno faltantes.
* **Impacto:** Alto (Bloquea la entrega final del software).
* **Mitigación:**
  * Configuraremos correctamente el paquete `cors` en el backend para permitir únicamente solicitudes desde la URL final de nuestro frontend.
  * Revisaremos rigurosamente que todas las variables del archivo `.env` local estén copiadas en el panel de variables de Railway antes de cada despliegue.

### Riesgo 4: Manipulación insegura de documentos (Seguridad de la SignApp)
* **Descripción:** Al desarrollar una aplicación que gestiona firmas y documentos PDF, manejamos información sensible. Cualquier vulnerabilidad podría exponer los documentos de los usuarios.
* **Impacto:** Crítico.
* **Mitigación:**
  * Validaremos estrictamente todos los datos que ingresan al backend utilizando la librería **Zod**.
  * Aplicaremos políticas de seguridad RLS (Row Level Security) directamente en las tablas de Supabase para garantizar que cada usuario solo vea y modifique sus propios documentos.
  * Mantendremos activas las librerías de seguridad (`helmet` y `express-rate-limit`) en el servidor Express para prevenir ataques comunes.