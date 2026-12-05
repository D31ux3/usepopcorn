# 🍿 usePopcorn

Aplicación web en React para buscar películas, ver sus detalles y llevar una lista personal de películas vistas con tu propia puntuación.

Proyecto hecho como parte de un curso de React, para practicar hooks, custom hooks, efectos y manejo de estado.

## Funcionalidades

- **Búsqueda de películas** en tiempo real usando la [OMDb API](https://www.omdbapi.com/) (a partir de 2 caracteres).
- **Detalle de cada película**: póster, año, duración, género, sinopsis, reparto, director y rating de IMDb.
- **Puntuación propia** de 1 a 10 con un componente de estrellas reutilizable (`StarRating`).
- **Lista de vistas** con resumen: cantidad de películas, promedio de rating IMDb, promedio de tu puntuación y duración promedio.
- **Persistencia** en `localStorage`: la lista se mantiene al recargar la página.
- **Atajos de teclado**: `Enter` enfoca y limpia el buscador, `Escape` cierra el detalle.
- Paneles colapsables y título de la pestaña que cambia según la película abierta.

## Tecnologías

- React 19
- Create React App (`react-scripts`)
- OMDb API
- CSS plano

## Conceptos de React aplicados

- `useState`, `useEffect`, `useRef`
- **Custom hooks**:
  - `useMovies`: búsqueda contra la API con `AbortController` para cancelar requests anteriores y evitar race conditions.
  - `useLocalStorageState`: estado sincronizado con `localStorage`.
  - `useKey`: suscripción a eventos de teclado con limpieza del listener.
- Composición de componentes con `children` (evitando prop drilling).
- Manejo de estados de carga y error.
- Componente reutilizable con props configurables y `PropTypes`.

## Estructura

```
src/
├── App.js                  # Componente raíz y estado principal
├── StarRating.js           # Componente de puntuación con estrellas
├── config.js               # API key de OMDb
├── components/
│   ├── Box.js              # Panel colapsable
│   ├── Loader.js           # Loader y mensaje de error
│   ├── MovieDetails.js     # Detalle de la película seleccionada
│   ├── MovieList.js        # Resultados de búsqueda
│   ├── NavBar.js           # Logo, buscador y cantidad de resultados
│   └── WatchedMovies.js    # Resumen y lista de películas vistas
└── hooks/
    ├── useKey.js
    ├── useLocalStorageState.js
    └── useMovies.js
```

## Cómo ejecutarlo

Requiere [Node.js](https://nodejs.org/).

```bash
git clone https://github.com/D31ux3/usepopcorn.git
cd usepopcorn
npm install
npm start
```

La app queda disponible en [http://localhost:3000](http://localhost:3000).

Para generar la versión de producción:

```bash
npm run build
```

### API key

La app usa una API key de OMDb definida en `src/config.js`. Podés pedir una gratis en [omdbapi.com/apikey.aspx](https://www.omdbapi.com/apikey.aspx) y reemplazarla ahí.
