### HU01 - Registro de usuario #1

**Como** usuario  
**quiero** crear una cuenta en la plataforma  
**para** poder gestionar y firmar mis documentos.

**Criterios de aceptación**

- El usuario debe proporcionar los datos requeridos para registrarse.
- El sistema debe validar que los campos obligatorios estén completos.
- El sistema debe impedir registrar un correo que ya exista.
- El usuario debe recibir confirmación cuando el registro sea exitoso.

### HU02 - Inicio de sesión #2

**Como** usuario registrado  
**quiero** iniciar sesión  
**para** acceder de forma segura a mis documentos.

**Criterios de aceptación**

- El usuario debe ingresar sus credenciales.
- El sistema debe validar las credenciales.
- Si son correctas, el usuario debe acceder a su cuenta.
- Si son incorrectas, el sistema debe mostrar un mensaje de error.
- El usuario no debe poder acceder a documentos pertenecientes a otros usuarios.

### HU03 - Cargar documento #3

**Como** usuario  
**quiero** cargar un documento a la plataforma  
**para** poder gestionarlo y posteriormente firmarlo.

**Criterios de aceptación**

- El usuario debe poder seleccionar un documento desde su dispositivo.
- El sistema debe validar el formato permitido.
- El sistema debe almacenar el documento.
- El documento debe aparecer en la lista de documentos del usuario.

### HU04 - Visualizar documento #4

**Como** usuario  
**quiero** visualizar un documento antes de firmarlo  
**para** verificar su contenido y decidir dónde colocar mi firma.

**Criterios de aceptación**

- El sistema debe mostrar el documento dentro de la plataforma.
- El usuario debe poder navegar entre sus páginas.
- El usuario debe poder seleccionar la ubicación de la firma.

### HU05 - Crear firma #5

**Como** usuario  
**quiero** crear mi firma utilizando una interfaz gráfica  
**para** incorporarla al documento digital.

**Criterios de aceptación**

- El sistema debe proporcionar un área para dibujar la firma.
- El usuario debe poder borrar y volver a realizar la firma.
- El sistema debe permitir confirmar la firma.
- La firma debe poder ser utilizada posteriormente en el documento.


### HU06 - Cargar firma como imagen #6

**Como** usuario  
**quiero** cargar una imagen de mi firma  
**para** utilizar una firma que ya tengo digitalizada.

**Criterios de aceptación**

- El sistema debe permitir seleccionar una imagen.
- El sistema debe validar el formato de la imagen.
- El sistema debe mostrar una vista previa.
- El usuario debe poder utilizar la imagen dentro del documento.


### HU07 - Posicionar firma #7

**Como** usuario  
**quiero** mover y posicionar mi firma dentro del documento  
**para** colocarla en el lugar correspondiente.

**Criterios de aceptación**

- La firma debe poder moverse dentro de la página.
- El usuario debe poder seleccionar la página donde desea colocarla.
- El usuario debe poder ajustar el tamaño de la firma.
- El sistema debe conservar la posición seleccionada.


### HU08 - Firmar documento #8

**Como** usuario  
**quiero** confirmar la firma del documento  
**para** generar una versión firmada del archivo.

**Criterios de aceptación**

- El sistema debe solicitar confirmación antes de finalizar la firma.
- El sistema debe generar una versión firmada del documento.
- El documento debe cambiar su estado a "Firmado".
- El sistema debe registrar la fecha y hora de la firma.


### HU09 - Descargar documento #9

**Como** usuario  
**quiero** descargar el documento firmado  
**para** almacenarlo o utilizarlo posteriormente.

**Criterios de aceptación**

- El usuario debe poder descargar los documentos que haya firmado.
- El archivo descargado debe conservar el contenido del documento.
- La firma debe aparecer en la ubicación seleccionada.


### HU10 - Consultar historial #10

**Como** usuario  
**quiero** consultar mi historial de documentos  
**para** conocer el estado de cada documento.

**Criterios de aceptación**

- El sistema debe mostrar los documentos del usuario.
- Cada documento debe mostrar su estado.
- Debe mostrarse la fecha de creación.
- Debe mostrarse la fecha de firma cuando corresponda.
- El usuario debe poder abrir los documentos disponibles.


### HU11 - Enviar documento para firma #11

**Como** usuario  
**quiero** enviar un documento a otra persona para que lo firme  
**para** realizar procesos de firma entre diferentes usuarios.

**Criterios de aceptación**

- El usuario debe poder indicar el destinatario.
- El sistema debe registrar el documento como pendiente.
- El destinatario debe poder visualizar el documento.
- El destinatario debe poder realizar la firma.
- El documento debe cambiar a estado "Firmado" después de completarse el proceso.


### HU12 - Implementar registro de auditoría  #12

**Como** usuario del sistema  
**quiero** que se registre automáticamente un historial de todas las acciones realizadas sobre los documentos  
**para** consultar un registro de auditoría claro, preciso y trazable de qué ocurrió, cuándo y quién lo ejecutó.

**Criterios de aceptación**

- El sistema debe registrar un evento de auditoría cada vez que se realice la **carga**, **envío**, **firma** o **descarga** de un documento.
- Cada registro de auditoría debe almacenar obligatoriamente:
  - Fecha y hora exacta del evento (timestamp).
  - Usuario que realizó la acción.
  - Documento involucrado.
  - Tipo de acción ejecutada.
- Debe existir una vista o mecanismo que permita consultar el historial completo de eventos asociados a un documento.
- Los registros de auditoría deben ser de solo lectura y no podrán ser modificados ni eliminados por los usuarios.


### HU13 - Notificaciones por correo electrónico #13

**Como** usuario del sistema  
**quiero** recibir notificaciones por correo electrónico sobre los eventos clave de los documentos  
**para** estar informado en tiempo real sobre las solicitudes de firma pendientes y la finalización de los procesos.

**Criterios de aceptación**

- El sistema debe enviar un correo electrónico automático al destinatario cuando se le asigne un documento para firmar.
- El correo de solicitud de firma debe incluir:
  - Nombre del remitente.
  - Nombre o título del documento.
  - Enlace directo a la plataforma para acceder al documento.
- El sistema debe enviar una notificación por correo al remitente cuando el destinatario complete la firma del documento.
- El sistema debe notificar a las partes involucradas si el proceso de firma es cancelado o rechazado (si aplica).
- En caso de fallo en el envío del correo electrónico, el sistema debe registrar el error sin interrumpir el flujo principal de la aplicación.



### HU14 - Configuración del servicio de correos #14

**Como** desarrollador del sistema  
**quiero** integrar y configurar un servicio de envío de correos electrónicos (SMTP/API)  
**para** garantizar la infraestructura técnica necesaria que permita el despacho automatizado de notificaciones.

**Criterios de aceptación**

- El sistema debe conectarse de forma segura a un proveedor de correo (ej. SendGrid, Mailgun o servidor SMTP) mediante credenciales cifradas en las variables de entorno.
- Se debe implementar una plantilla base de correo responsive para mantener una identidad visual consistente.
- La integración debe gestionar el envío asíncrono de correos para evitar bloquear las peticiones de la API o la interfaz de usuario.
- El sistema debe capturar y registrar en logs cualquier fallo de autenticación o error de red al intentar conectar con el servidor SMTP/API.