Agenda Escolar 📚

EN DESARROLLO, manejo de sesiones y horario en funcionamiento, CRUD de materias en desarrollo.

Aplicación web desarrollada con Node.js
, Express
, Handlebars
, sesiones y MySQL para la gestión de tareas y actividades escolares.

📌 Descripción

Este proyecto consiste en una agenda escolar web donde los usuarios pueden:

Registrarse e iniciar sesión
Gestionar tareas escolares
Organizar actividades por fecha
Mantener sesiones activas
Administrar información almacenada en MySQL

La aplicación está orientada a estudiantes y docentes que necesiten una plataforma sencilla para el control de actividades académicas.

🚀 Tecnologías utilizadas
Node.js
Express
Handlebars
MySQL
express-session
bcryptjs
HTML5
CSS3
JavaScript
📂 Estructura del proyecto
agenda-escolar/
│
├── src/
│   ├── controllers/
│   ├── middleware/
│   ├── public/
│   ├── routes/
│   ├── views/
│   ├── app.js
│   └── database.js
│
├── database/
│   └── db.sql
│
├── .env
├── package.json
└── README.md
⚙️ Instalación
1. Clonar el repositorio
2. Entrar al proyecto
cd agenda-escolar
3. Instalar dependencias
npm install
4. Configurar variables de entorno

Crear un archivo .env

PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=agenda_escolar

SESSION_SECRET=secret
5. Importar la base de datos

Ejecutar el archivo:

database/db.sql

en MySQL.

6. Ejecutar el proyecto
npm run dev

7. Probamos la plataforma con las credenciasles que insertamos:
Usuario comun: Momo Pass: 123456
Usuario admin: admin Pass: 123456

🔐 Funcionalidades
Inicio de sesión
Registro de usuarios
Manejo de sesiones
CRUD de tareas
Protección de rutas
Base de datos MySQL
Plantillas dinámicas con Handlebars

📚 Objetivo del proyecto

Desarrollar una aplicación web que permita mejorar la organización escolar mediante el registro y administración de actividades académicas utilizando tecnologías backend y bases de datos relacionales.

🔮 Mejoras futuras
Calendario interactivo
Notificaciones
Roles de usuario
Recuperación de contraseña
Subida de archivos
Diseño responsive
API REST
Implementación con JWT
👨‍💻 Autor

Desarrollado por Momokameo

📄 Licencia

Este proyecto es únicamente con fines educativos.
