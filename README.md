# API de Gestión de Hábitos

API REST desarrollada con Node.js y Express que permite gestionar hábitos mediante operaciones de altas, bajas y cambios (CRUD). La aplicación utiliza MongoDB Atlas como base de datos en la nube y Mongoose como ODM para la modelación de datos.

---

## Tecnologías Utilizadas

- Node.js
- Express
- MongoDB Atlas
- Mongoose
- dotenv
- cors

---

## Características

- Crear hábitos
- Obtener lista de hábitos
- Actualizar hábitos existentes
- Eliminar hábitos
- Conexión a base de datos en la nube (MongoDB Atlas)
- Variables de entorno para configuración segura

---

## Instalación y Ejecución

1. Clonar el repositorio:

git clone https://github.com/TU_USUARIO/habitos-api.git

2. Instalar dependencias:

npm install

3. Crear archivo `.env` en la raíz del proyecto:

MONGO_URI=tu_cadena_de_conexion
PORT=3000

4. Ejecutar en modo desarrollo:

npm run dev

Servidor disponible en:
http://localhost:3000

---

## Endpoints Disponibles

### Crear hábito
POST /api/habitos

### Obtener todos los hábitos
GET /api/habitos

### Actualizar hábito
PUT /api/habitos/:id

### Eliminar hábito
DELETE /api/habitos/:id

---

## Estructura del Proyecto

habitos-api/
│
├── models/
├── routes/
├── server.js
├── .env
├── package.json
└── README.md

---

## Autor

Desarrollado como proyecto académico para la configuración de un servidor Express conectado a MongoDB Atlas.
