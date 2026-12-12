# Catálogo de películas

Aplicación web para buscar películas y llevar una lista de favoritas y otra de vistas, con cuentas de usuario.

## Funcionalidades

- Búsqueda de películas en la API de [OMDb](https://www.omdbapi.com/), con debounce mientras se escribe.
- Lista de **favoritas** y lista de **películas vistas**, guardadas por usuario.
- Registro e inicio de sesión con Supabase Auth, con validación de formularios (Yup).
- Rutas protegidas: las listas solo se ven con la sesión iniciada.

## Stack

React · TypeScript · Vite · Supabase · Tailwind CSS · shadcn/ui · React Router

## Cómo correrlo

```bash
npm install
cp .env.example .env   # completar con la URL y la clave pública de tu proyecto de Supabase
npm run dev
```

## Autor

Benjamín Bernardi Gimenez · [GitHub](https://github.com/GBBk)
