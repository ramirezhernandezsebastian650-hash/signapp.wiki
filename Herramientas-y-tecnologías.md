# Frontend

# React + TypeScript

Se propone utilizar **React** para desarrollar la interfaz web.

Ventajas:

- Permite crear componentes reutilizables.
- Facilita el desarrollo de interfaces dinámicas.
- Tiene un ecosistema amplio.
- Es adecuado para crear un visualizador de documentos y una interfaz interactiva de firma.

Se recomienda utilizar **TypeScript** para mejorar la seguridad y organización del código.

# Backend / API

# Node.js + NestJS

Se propone utilizar **Node.js** junto con **NestJS** para desarrollar el backend.

Ventajas:

- Permite desarrollar APIs REST.
- Utiliza TypeScript.
- Facilita la organización por módulos.
- Es adecuado para manejar autenticación, usuarios, documentos y firmas.
- Permite posteriormente incorporar otros servicios.

# Base de datos

# PostgreSQL

PostgreSQL sería una buena opción para almacenar:

- Usuarios.
- Documentos.
- Firmas.
- Envíos.
- Estados.
- Registros de auditoría.

Es una base de datos relacional robusta y adecuada para las relaciones existentes entre estas entidades.

# Almacenamiento de archivos

Los documentos PDF y las imágenes de las firmas deberían almacenarse en un servicio de almacenamiento de objetos, en lugar de guardar directamente los archivos dentro de PostgreSQL.

Por ejemplo:

- Amazon S3.
- Google Cloud Storage.
- Azure Blob Storage.

# Cloud

Una alternativa para el proyecto sería utilizar **AWS**, con una arquitectura como:

- Frontend → S3 + CloudFront.
- Backend → ECS/Fargate o servicio equivalente.
- Base de datos → Amazon RDS PostgreSQL.
- Documentos → Amazon S3.
- Autenticación → servicio propio mediante JWT o Amazon Cognito.
- HTTPS → AWS Certificate Manager / CloudFront.

También sería posible utilizar otra plataforma cloud como Google Cloud o Azure.

---

# 4.8. API propuesta

La comunicación entre frontend y backend se realizará mediante una API REST.

Algunos endpoints iniciales serían:

### Usuarios

```text
POST /api/auth/register
POST /api/auth/login
GET  /api/users/me
```

# Documentos

```text
POST   /api/documents
GET    /api/documents
GET    /api/documents/:id
DELETE /api/documents/:id
```

# Firmas

```text
POST /api/signatures
GET  /api/signatures
POST /api/documents/:id/sign
```

# Envíos

```text
POST /api/documents/:id/send
GET  /api/documents/pending
POST /api/documents/:id/accept
```

# Auditoría

```text
GET /api/documents/:id/audit
```

Estos endpoints son una propuesta inicial y pueden modificarse durante la implementación.

---