## 1.1 Problemática
La firma manuscrita sobre papel sigue siendo el mecanismo predeterminado para formalizar acuerdos: contratos de arrendamiento, acuerdos de confidencialidad (NDA), formularios internos, cotizaciones o actas. Este proceso implica imprimir, firmar físicamente, escanear y reenviar por correo, lo que genera varios problemas concretos:

* **Demoras en el cierre de acuerdos** cuando las partes no están en el mismo lugar.
* **Pérdida o extravío de documentos físicos**, y dificultad para consultar su historial.
* **Falta de trazabilidad:** no queda evidencia clara de quién firmó, cuándo y desde dónde.
* **Costos** de impresión, escaneo y almacenamiento físico.
* **Dependencia de plataformas de pago costosas** (DocuSign, Adobe Sign) para necesidades simples de una PyME o un equipo pequeño.

---

## 1.2 Relevancia
La firma electrónica es un habilitador clave de la transformación digital y del trabajo remoto: permite formalizar acuerdos sin presencia física, reduce tiempos de gestión documental y, cuando incluye evidencia de auditoría (hash, IP, fecha/hora), aporta el respaldo necesario para sustentar la validez de la firma ante un eventual reclamo, en línea con marcos como la Ley 527 de 1999 en Colombia (equivalencia funcional del documento electrónico) y con buenas prácticas equivalentes a eIDAS en la Unión Europea.

---

## 1.3 Qué se realizará
Se construirá una plataforma web (frontend + backend/API + base de datos), desplegable en la nube, que permite:

* **Registrar usuarios** y autenticarlos de forma segura.
* **Subir documentos PDF** y definir uno o varios firmantes por documento.
* **Firmar de dos formas:** dibujando la firma a mano en un lienzo (canvas) dentro del navegador, o subiendo una imagen de la firma ya existente (PNG/JPG).
* **Ubicar la firma sobre el documento** y generar un PDF final firmado, con hash de integridad.
* **Notificar a los firmantes por correo** y hacer seguimiento del estado de cada documento (pendiente, en proceso, firmado, rechazado).
* **Registrar un historial de auditoría** de cada acción relevante sobre el documento.

---

## 1.4 A quién está dirigido
La plataforma está dirigida principalmente a:

* PyMEs
* Profesionales independientes
* Equipos de recursos humanos o legales de tamaño pequeño/mediano

Está diseñada para organizaciones que necesitan formalizar documentos con firma de una o varias personas, sin requerir la complejidad ni el costo de plataformas empresariales de firma electrónica.

---

## 1.5 Funcionalidades relevantes
* **Autenticación de usuarios:** Registro e inicio de sesión.
* **Gestión de archivos:** Carga y administración de documentos PDF.
* **Flujo de trabajo:** Invitación y seguimiento de firmantes.
* **Mecanismos de firma:** 
  * Firma manuscrita mediante mouse.
  * Firma mediante carga de imagen (PNG/JPG).
* **Edición e integración:** Ubicación precisa de la firma sobre el documento (posición y página).
* **Seguridad y procesamiento:** Generación del PDF final firmado con verificación de integridad (hash).
* **Comunicación:** Notificaciones automatizadas por correo electrónico.
* **Monitoreo:** Panel de estado y descarga del documento firmado.
* **Trazabilidad:** Registro de auditoría (*quién, cuándo y desde dónde*).