# Proyecto: Detalle de Pelicula y Actor

Este repositorio contiene una entrega academica para la asignatura de Programacion Web.
El objetivo es construir dos paginas web con HTML y CSS:

- Detalle de una pelicula
- Detalle de un actor

Ambas paginas aplican los conceptos vistos en clase:

- Maquetacion con Flexbox
- Estilos en archivo CSS externo
- Diseno responsivo con Media Queries

## Estructura del proyecto

```text
MoviesProject/
|-- index.html
|-- actor.html
|-- README.md
`-- css/
    `-- styles.css
```

## Paginas incluidas

### 1) index.html (Detalle de pelicula)

Muestra informacion principal de una pelicula:

- Poster
- Titulo
- Metadatos (fecha, genero, duracion)
- Resumen
- Datos adicionales (presupuesto, recaudacion, idioma, estado)
- Lista horizontal del reparto principal

### 2) actor.html (Detalle de actor)

Muestra informacion principal de un actor:

- Fotografia
- Nombre
- Metadatos personales/profesionales
- Biografia corta
- Tarjetas de datos destacados
- Lista horizontal de peliculas conocidas

## Estilos y decisiones de diseno

Todo el estilo se centraliza en css/styles.css.

Se aplican:

- Variables CSS para colores y consistencia visual
- Tipografias de Google Fonts
- Sombras, bordes redondeados y jerarquia visual
- Componentes reutilizables (cards, pills, secciones)

## Uso de Flexbox

Se utiliza Flexbox en varias zonas clave:

- Encabezado principal
- Contenedores de hero (pelicula/actor)
- Filas de datos y tarjetas
- Alineacion de secciones y navegacion

Esto permite distribuir elementos de forma flexible y mantener buena legibilidad.

## Responsividad (Media Queries)

El proyecto incluye breakpoints para escritorio, tablet y celular:

- max-width: 960px
- max-width: 760px
- max-width: 520px

Ajustes principales:

- Reacomodo de layouts de horizontal a vertical
- Escalado tipografico
- Ajustes de paddings y tamanos de imagen
- Mejor adaptacion de header y footer en pantallas pequenas

## Navegacion

- Desde index.html se puede acceder al detalle de actor
- Desde actor.html se puede volver a la pagina de pelicula

## Capturas de pantalla

### Vista de actor

![Vista detalle de actor](media/Screenshot%202026-03-21%20230448.png)

### Vista de pelicula

![Vista detalle de pelicula](media/Screenshot%202026-03-21%20230532.png)