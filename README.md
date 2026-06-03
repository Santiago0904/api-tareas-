# API Tareas

Servidor básico en Node.js y TypeScript usando Express.

Esta aplicación es una base para construir una API de tareas con una estructura por capas clara y organizada.

## Qué incluye

- `src/server.ts`: punto de entrada que arranca el servidor
- `src/app.ts`: configuración de Express, middleware y rutas
- `src/config/`: configuración y carga de variables de entorno
- `src/routes/`: definición de rutas HTTP
- `src/controllers/`: lógica de controladores que maneja peticiones y respuestas
- `src/services/`: lógica de negocio y reglas de aplicación
- `src/models/`: tipos e interfaces de datos
- `src/middlewares/`: middleware de validación y manejo de errores
- `src/utils/`: utilidades compartidas
- `tests/`: pruebas automatizadas

## Cómo usar

1. Instala dependencias:

   ```bash
   npm install
   ```

2. Levanta el servidor en modo desarrollo:

   ```bash
   npm run dev
   ```

3. Abre `http://localhost:3000` en tu navegador o usa una herramienta como Postman.

## Objetivo

El objetivo de este proyecto es tener una base simple, pero bien organizada, para desarrollar una API con TypeScript y Express.

