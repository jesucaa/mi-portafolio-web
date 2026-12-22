# Mi Portafolio Web

Portafolio personal de **Jesús Mendoza**, ingeniero de software enfocado en desarrollo web y diseño UX/UI.

Esta es la **versión 1**: una página estática, limpia y honesta. La sección de Proyectos está vacía a propósito mientras construyo proyectos de mayor impacto; prefiero mostrar trabajo real que rellenar con ejercicios.

## Secciones

- **Inicio** — presentación y enlaces a mis redes profesionales.
- **Servicios** — desarrollo web y diseño UX/UI.
- **Proyectos** — en construcción. Mientras tanto, mi código público vive en [GitHub](https://github.com/jesucaa).

## Tecnologías

- HTML5 semántico
- CSS3 (con `normalize.css` para partir de una base consistente entre navegadores)
- Diseño responsivo, verificado en móvil y escritorio

Sin frameworks ni JavaScript: esta versión busca dominar los fundamentos antes de sumar herramientas.

## Estructura del proyecto

```text
mi-portafolio-web/
├── index.html        # Única página: Inicio, Servicios y Proyectos
├── css/
│   ├── normalize.css # Base consistente entre navegadores
│   └── style.css     # Estilos propios
├── img/              # Foto, avatar e iconos
└── .gitignore        # Archivos que Git debe ignorar
```

## Cómo verlo localmente

Clona el repositorio y sirve la carpeta con cualquier servidor estático:

```bash
git clone https://github.com/jesucaa/mi-portafolio-web.git
cd mi-portafolio-web
python3 -m http.server 8000
```

Luego abre `http://localhost:8000` en tu navegador. También puedes abrir `index.html` directamente o usar la extensión Live Server de VS Code.

## Versionado

Este proyecto usa [versionado semántico](https://semver.org/lang/es/): cada versión publicada lleva un tag anotado y su release en GitHub. Los cambios de cada versión están en el [CHANGELOG](CHANGELOG.md).

## Objetivo

- **v2**: reconstruir los estilos con Sass y Gulp, aplicando lo aprendido en mi curso de desarrollo web.
- Agregar proyectos de alto impacto a la sección de Proyectos conforme los termine.

## Autor

**Jesús Mendoza** — [GitHub](https://github.com/jesucaa) · [LinkedIn](https://www.linkedin.com/in/jesus-mendoza-mendoza/)
