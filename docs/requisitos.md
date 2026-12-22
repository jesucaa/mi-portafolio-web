# Requisitos - Portafolio Web v2

## 1. Introducción y problema
La primera versión quedó limpia pero no tiene proyectos. El autor solicita una versión 2 que diga rápido quién es, qué hace y dónde está su trabajo real
## 2. Objetivo
El tono habla primero a quien quiere contratar un servicio y el botón principal lleva al contacto; el empleo se atiende con la evidencia (proyectos, GitHub, LinkedIn).
- Principal: clientes freelance. Escribirme por WhatsApp.
- Secundario: Conseguir empleo. Correo, GitHub y LinkedIn.
## 3. Actores
- Cliente: Busca contratar un servicio
- Reclutador: Busca un visto bueno en el portafolio web. Buenos proyectos para ver la forma en que trabaja el autor de la web.
- Autor: Actualiza proyectos y datos de contacto
## 4. Alcance
Editorial claro y breve, y claridad.
1. Hero
2. Proyectos: social-audit y este portafolio web como caso de proceso de desarrollo de software.
3. Sobre mí
4. Contacto
## 5. Fuera de alcance
1. Sin blog y sin precios visibles.
    - Se cotiza por WhatsApp caso por caso hasta tener un piso real tras las primeras cotizaciones.
    - En los servicios: el "desde $x" puede venir en una v2.1
2. Sin barras de habilidades
3. Sin proyectos de relleno
4. Sin animaciones 3D:
    - Esto puede venir en una v3 si el uso lo pide
## 6. Requisitos funcionales
- **RF-001.** El sistema debe permitir al visitante navegar entre las secciones principales del sitio:
    - Mueve al visitante desplazando la vista o cargando la sección correspondiente al seleccionar cada enlace.
- **RF-002.** El sistema debe mostrar en pantalla la presentación del perfil profesional (Hero):
    - Mostrando información principal del autor:
        - Nombre.
        - Título de especialidad.
        - Servicios que ofrece.
        - Proyectos concretos. (**RF-003**)
        - Medios de contacto. (**RF-004**)
- **RF-003.** El sistema debe mostrar un listado de proyectos destacados:
    - Presentando para cada uno su título, imagen de muestra, descripción breve, tecnologías utilizadas y enlaces al repositorio o demostración en vivo.
- **RF-004.** El sistema debe permitir al visitante acceder a los canales de contacto:
    - Botón Principal:
        - WhatsApp: enlace `wa.me` con mensaje prellenado (abre en una nueva pestaña).
    - Botones secundarios:
        - GitHub: abre en una nueva pestaña.
        - LinkedIn: abre en una nueva pestaña.
        - Correo electrónico: utiliza protocolo `mailto:`.
- **RF-005.** El sistema debe presentar la información biográfica y profesional del autor:
    - Incluyendo su perfil académico y experiencia relevante, en un máximo de dos frases. Las tecnologías se muestran en cada proyecto (RF-003), sin lista ni barras de habilidades.
## 7. Requisitos no funcionales
- **RNF-001 (Compatibilidad / Usabilidad).** El sistema debe adaptar su diseño y distribución visual correctamente:
    - Resoluciones desde 320 px (móviles) hasta 1920 px (escritorio), evitando desbordamientos horizontales o elementos superpuestos.
- **RNF-002 (Rendimiento).** El sistema debe ofrecer tiempos de carga óptimos:
    - Sitio web estático (HTML, CSS y JS sin frameworks pesados) con tiempo de carga inicial menor a 2 segundos y puntuación mínima de 90/100 en Google Lighthouse.
- **RNF-003 (Accesibilidad).** El sistema debe cumplir con criterios básicos de accesibilidad web (WCAG 2.1 AA):
    - Relación de contraste mínima de 4.5:1, una única etiqueta `<h1>` y atributos `alt` descriptivos en todas las imágenes.
- **RNF-004 (Mantenibilidad).** El sistema debe contar con una arquitectura de código modular:
    - Estilos estructurados en Sass y automatización de compilación mediante Gulp.
- **RNF-005 (Despliegue / Portabilidad).** El sistema debe generarse como un sitio estático compatible con despliegue continuo en Netlify desde un repositorio en GitHub.
- **RNF-006 (Idioma / Localización).** El sistema debe presentarse exclusivamente en español:
    - Sin selector de idioma ni duplicación de contenidos.
## 8. Criterios de aceptación
- **CA-001 (Identidad y propuesta de valor - RF-002):** 
    - Al cargar el sitio, el nombre del autor, su título (*Ingeniero de Software*) y su oferta de servicios (*desarrollo web*) son visibles sin necesidad de hacer scroll tanto en móvil (360 px) como en escritorio (1366 px / 1920 px).
- **CA-002 (Brevedad y lectura rápida - RF-002, RF-005):** 
    - La totalidad del texto visible en el portafolio no supera las 300 palabras, permitiendo su lectura completa en menos de un minuto.
- **CA-003 (Navegación funcional - RF-001):** 
    - Todos los enlaces de la barra de navegación desplazan la vista o cargan la sección correspondiente sin enlaces rotos ni errores en consola.
- **CA-004 (Proyectos verificables - RF-003):** 
    - Cada proyecto listado incluye título, imagen, descripción breve, tecnologías y al menos un enlace activo hacia un repositorio real o demostración en vivo.
- **CA-005 (Contacto principal inmediato - RF-004):** 
    - El botón principal de WhatsApp es visible sin hacer scroll en móvil y escritorio, y al seleccionarlo abre una nueva pestaña hacia `wa.me` con un mensaje prellenado.
- **CA-006 (Canales secundarios accesibles - RF-004):** 
    - El acceso a GitHub es visible desde la sección Hero sin hacer scroll, y tanto GitHub, LinkedIn como el correo electrónico (`mailto:`) redirigen correctamente a sus destinos correspondientes.
- **CA-007 (Calidad técnica y responsividad - RNF-001, RNF-002, RNF-003):** 
    - El sitio se visualiza sin desbordamiento horizontal entre 320 px y 1920 px, obtiene al menos 90/100 en rendimiento en Google Lighthouse y cumple con un único `<h1>`, contraste suficiente y atributos `alt` en imágenes.
