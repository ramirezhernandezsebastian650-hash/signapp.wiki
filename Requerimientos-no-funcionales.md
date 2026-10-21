| ID | Atributo | Requerimiento No Funcional | Prioridad |
| :--- | :--- | :--- | :--- |
| **RNF01** | Seguridad | La comunicación entre el navegador y la API debe estar cifrada mediante HTTPS (TLS 1.2 o superior). | Alta |
| **RNF02** | Seguridad | Las contraseñas de los usuarios deben guardarse cifradas utilizando un algoritmo de hashing seguro (bcrypt). | Alta |
| **RNF03** | Seguridad | El acceso a la plataforma debe estar protegido mediante tokens JWT para validar cada petición a la API. | Alta |
| **RNF04** | Seguridad | Las carpetas de almacenamiento de documentos (S3/Cloud) no deben ser públicas; solo accesibles vía URLs firmadas. | Alta |
| **RNF05** | Disponibilidad | La aplicación web debe estar desplegable en la nube garantizando un uptime mínimo del 99%. | Alta |
| **RNF06** | Rendimiento | Las respuestas HTTP de la API deben tardar menos de 200 ms en condiciones normales de operación. | Alta |
| **RNF07** | Rendimiento | El tiempo de renderizado y visualización de un documento PDF en el navegador no debe superar los 2 segundos. | Alta |
| **RNF08** | Escalabilidad | El backend debe ser apátrida (stateless) para permitir escalado horizontal automático según la carga de tráfico. | Media |
| **RNF09** | Compatibilidad | La interfaz web debe ser plenamente funcional y adaptable (responsive) en Chrome, Firefox, Safari y Edge. | Media |
| **RNF10** | Mantenibilidad | El código fuente del backend debe estar estructurado en capas (Controllers, Services, Repositories) para facilitar su mantenimiento. | Media |