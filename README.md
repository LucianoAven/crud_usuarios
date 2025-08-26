# CRUD de Usuarios - Node.js & Express

Este proyecto es una API REST creada con **Node.js** y **Express** que permite gestionar una lista de usuarios almacenados en memoria.

## Validaciones

- Todos los campos (`nombre`, `email`, `edad`) son obligatorios al crear un usuario.
- El `email` debe ser único y no vacío.

## Estructura del proyecto

- index.js # Punto de entrada principal
- users.routes.js # Definición de rutas
- users.controllers.js # Lógica de negocio
- usuarios.json # Base de datos simulada en JSON
- package.json # Configuración de dependencias

## Cómo ejecutar

1. Clonar el repositorio y posicionarse sobre el:

    git clone https://github.com/LucianoAven/crud_usuarios.git
    cd crud_usuarios

2. Instalar dependencias:

    npm install

3. Ejecutar servidor:

    npm run dev

## Tecnologías utilizadas

- Node.js
- Express
- Nodemon (modo desarrollo)