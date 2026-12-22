# flags

Colección de banderas de países y su organización territorial en formato **SVG autocontenido** con diseño geométrico plegado, listas para usarse directamente en web mediante etiquetas `<img>` o CSS sin dependencias externas.

Actualmente el repositorio incluye **España**, sus **17 comunidades autónomas** y **2 ciudades autónomas**, y está estructurado para escalar progresivamente a otros países y subdivisiones territoriales.

## Características

- **Archivos independientes:** cada `.svg` incluye su contenido vectorial incrustado (Base64), por lo que funciona directamente en `<img src="...">` y en previsualizaciones de GitHub.
- **Estilo visual unificado:** mismo ángulo de pliegue, proporciones (`248×188`) y sombreado en todas las banderas.
- **Estructura escalable:** organizada por código de país [ISO 3166-1 alpha-2](https://es.wikipedia.org/wiki/ISO_3166-1) (`es/`, `fr/`, etc.).

## Estructura del repositorio

```text
.
├── es/
│   ├── espana.svg
│   ├── andalucia.svg
│   ├── aragon.svg
│   └── ...
└── README.md
```

## Uso

### En HTML

```html
<img src="es/espana.svg" alt="Bandera de España" width="62" height="47">
```

### En CSS

```css
.flag-es {
  display: inline-block;
  width: 62px;
  height: 47px;
  background: url("es/espana.svg") no-repeat center / contain;
}
```

### Vía CDN (jsDelivr)

```html
<img src="[https://cdn.jsdelivr.net/gh/amachado8/flags@main/es/espana.svg](https://cdn.jsdelivr.net/gh/amachado8/flags@main/es/espana.svg)" alt="Bandera de España" width="62" height="47">
```

## Banderas disponibles

### España (`es/`)

| Vista previa | Territorio | Archivo | Fuente original |
| :---: | :--- | :--- | :--- |
| <img src="es/espana.svg" width="48" alt="España"> | España | `espana.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_Spain.svg) |
| <img src="es/ccaa/andalucia.svg" width="48" alt="Andalucía"> | Andalucía | `andalucia.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bandera_de_Andaluc%C3%ADa.svg) |
| <img src="es/ccaa/aragon.svg" width="48" alt="Aragón"> | Aragón | `aragon.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bandera_de_Arag%C3%B3n.svg) |
| <img src="es/ccaa/asturias.svg" width="48" alt="Principado de Asturias"> | Asturias | `asturias.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_Asturias.svg) |
| <img src="es/ccaa/cantabria.svg" width="48" alt="Cantabria"> | Cantabria | `cantabria.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_Cantabria.svg) |
| <img src="es/ccaa/castilla_la_mancha.svg" width="48" alt="Castilla-La Mancha"> | Castilla-La Mancha | `castilla_la_mancha.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_Castile-La_Mancha.svg) |
| <img src="es/ccaa/castilla_leon.svg" width="48" alt="Castilla y León"> | Castilla y León | `castilla_leon.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_Castile_and_Le%C3%B3n.svg) |
| <img src="es/ccaa/cataluna.svg" width="48" alt="Cataluña"> | Cataluña | `cataluna.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_Catalonia.svg) |
| <img src="es/ccaa/ceuta.svg" width="48" alt="Ceuta"> | Ceuta | `ceuta.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_Ceuta.svg) |
| <img src="es/ccaa/comunidad_valenciana.svg" width="48" alt="Comunidad Valenciana"> | Comunidad Valenciana | `comunidad_valenciana.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_the_Land_of_Valencia_(official).svg) |
| <img src="es/ccaa/extremadura.svg" width="48" alt="Extremadura"> | Extremadura | `extremadura.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_Extremadura,_Spain_(with_coat_of_arms).svg) |
| <img src="es/ccaa/galicia.svg" width="48" alt="Galicia"> | Galicia | `galicia.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_Galicia.svg) |
| <img src="es/ccaa/islas_baleares.svg" width="48" alt="Islas Baleares"> | Islas Baleares | `islas_baleares.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_the_Balearic_Islands.svg) |
| <img src="es/ccaa/islas_canarias.svg" width="48" alt="Islas Canarias"> | Islas Canarias | `islas_canarias.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_the_Canary_Islands.svg) |
| <img src="es/ccaa/larioja.svg" width="48" alt="La Rioja"> | La Rioja | `larioja.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_La_Rioja_(Spain).svg) |
| <img src="es/ccaa/madrid.svg" width="48" alt="Comunidad de Madrid"> | Comunidad de Madrid | `madrid.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_the_Community_of_Madrid.svg) |
| <img src="es/ccaa/melilla.svg" width="48" alt="Melilla"> | Melilla | `melilla.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_Melilla.svg) |
| <img src="es/ccaa/murcia.svg" width="48" alt="Región de Murcia"> | Región de Murcia | `murcia.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_the_Region_of_Murcia.svg) |
| <img src="es/ccaa/navarra.svg" width="48" alt="Navarra"> | Navarra | `navarra.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bandera_de_Navarra.svg) |
| <img src="es/ccaa/paisvasco.svg" width="48" alt="País Vasco"> | País Vasco | `paisvasco.svg` | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Flag_of_the_Basque_Country.svg) |

## Añadir nuevos países o subdivisiones

1. Descarga los SVG base desde Wikimedia Commons verificando que su licencia permita redistribución y obras derivadas.
2. Añade la tabla correspondiente en este `README.md` con el enlace a cada fuente original.

## Licencias y atribución

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

- **Banderas SVG:** publicadas bajo licencia [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
  - Los archivos son obras derivadas basadas en vectores de **Wikimedia Commons**, enlazados individualmente en las tablas anteriores. Si reutilizas o modificas estas banderas, debes mantener la atribución correspondiente (incluyendo la de los autores originales indicados en cada ficha de Wikimedia) y distribuir las obras derivadas bajo la misma licencia.