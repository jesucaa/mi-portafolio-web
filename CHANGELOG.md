# Changelog

Todos los cambios importantes de este proyecto se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa [versionado semántico](https://semver.org/lang/es/).

## [Sin publicar]

### Por hacer antes de publicar la v1.0.0

- Push de la rama `chore/cierre-v1`, pull request y merge a `main`.
- Tag anotado `v1.0.0` y primera release en GitHub.

## [1.0.0] - pendiente de publicar

Primera versión cerrada y etiquetada del portafolio. El objetivo de esta versión no fue agregar funciones, sino dejar una base limpia y honesta sobre la que construir la v2.

### Agregado

- `.gitignore` para que Git deje de rastrear archivos que no pertenecen al proyecto.
- Sección de Proyectos con un mensaje honesto de "en construcción" y enlace a GitHub, en lugar de proyectos de relleno.
- Este CHANGELOG y un README completo que explica qué es el proyecto, cómo verlo localmente y qué sigue.

### Cambiado

- Jerarquía de encabezados corregida: un solo `h1` en la página, con el tamaño visual conservado desde CSS.
- Textos alternativos (`alt`) útiles en las imágenes y `rel="noopener noreferrer"` en los enlaces externos.

### Corregido

- Código comentado y un `</div>` extra en el HTML del hero.
- CSS muerto de las tarjetas de proyectos retiradas, verificado con `grep` hasta dejar solo los selectores en uso.

### Eliminado

- Los 6 proyectos anteriores, que ya no representan el nivel ni la dirección del trabajo que quiero mostrar.
- Las 9 imágenes que solo usaban esos proyectos.
- La carpeta `snippets/` (formulario de contacto y PHP de envío que nunca funcionó) y el `.DS_Store` que estaba versionado por accidente.