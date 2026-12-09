 Plantilla de práctica: Valhalla

Base hecha con HTML y CSS puro. No incluye JavaScript, npm, Tailwind, Bootstrap ni instrucciones ocultas.

## Cómo usarla

1. Abre `index.html` en el navegador.
2. Personaliza el nombre, los textos, el aspecto de la ilustración y los espaciados hasta que puedas justificar cada decisión.
3. Comprueba en 375 px y 1440 px. La navegación se desplaza horizontalmente en pantallas estrechas para no depender de JavaScript.
4. Valida el HTML antes de entregar y añade tus capturas, decisiones técnicas y enlaces reales al README de tu repositorio.

## Decisiones que debes poder explicar

- `header`, `main`, `section`, `nav`, `article`, `footer` y `details` dan significado al contenido y mejoran la navegación asistida.
- Grid se usa para columnas y tarjetas; Flexbox, para alineaciones de una dimensión.
- Los formularios tienen `label` accesible, `type="email"`, `autocomplete` y `required`.
- La interfaz parte de móvil y se amplía desde 700 px y 900 px.

Antes de presentar, adapta esta base a tus propias decisiones y documenta honestamente cualquier apoyo que hayas usado, conforme a las reglas visibles de la prueba.

## Ruta de trabajo para completar la prueba

La plantilla ya sigue el recorrido del anexo: tema oscuro con acento lima, hero, Nosotros, servicios, FAQ, boletín, testimonios y pie. Trabaja en este orden:

1. **Prepara tu repositorio.** Crea tu propio repositorio con el nombre solicitado. Copia allí index.html y la carpeta css. Haz un primer commit con la estructura inicial. Úsala para entender y adaptar el trabajo, no para entregarla sin revisarla.
2. **Entiende el mapa HTML.** El header contiene la navegación; hero es la portada y suscripción; about es Nosotros; services es Cómo funciona; faq contiene preguntas; newsletter es el boletín; testimonials son las tarjetas y footer cierra el sitio. Todos los enlaces apuntan a una sección real.
3. **Revisa los tokens.** En la primera parte de styles.css están los colores, Inter y los radios. Haz cambios desde esas variables para que el diseño conserve coherencia.
4. **Haz primero móvil a 375 px.** Comprueba que el hero, los formularios y tarjetas caben bien. La navegación se desplaza horizontalmente en móvil para funcionar sin JavaScript.
5. **Amplía a escritorio.** A 700 px aparecen las columnas y a 900 px se afina el espacio. Prueba también a 1440 px y compara composición, jerarquía y espacios con el anexo.
6. **Mejora visualmente.** Si eliges una imagen, guárdala en assets/img y escribe un texto alternativo útil. La ilustración de código actual es un marcador CSS que puedes reemplazar.
7. **Comprueba accesibilidad.** Usa Tab: deben verse los focos, el enlace de salto, todos los enlaces, los formularios y los elementos FAQ. Los campos ya tienen label accesible, type email, autocomplete y required.
8. **Valida y documenta.** Valida tu HTML, añade capturas a 375 px y 1440 px, tus enlaces reales de repositorio/GitHub Pages y tres decisiones técnicas explicadas con tus palabras.

### Decisiones que puedes defender

- Las etiquetas semánticas permiten que lectores de pantalla y teclado entiendan las zonas de la página.
- Grid organiza columnas y tarjetas; Flexbox resuelve alineaciones lineales.
- El enfoque mobile-first evita reducir a la fuerza una maqueta de escritorio.
- Los tres enlaces bajo testimonios llevan a cada tarjeta: una alternativa estática que no requiere JavaScript.

## Requisitos visibles cubiertos por esta base

| Requisito | Cómo lo resuelve la plantilla |
| --- | --- |
| Una sola página | Todos los enlaces internos apuntan a identificadores dentro del mismo documento. |
| HTML semántico | Se usan header, nav, main, section, article, form y footer según el significado del contenido. |
| CSS propio | Todo el aspecto está en css/styles.css; no hay librerías ni framework CSS. |
| Sin JavaScript | No hay archivos JavaScript, etiquetas script, eventos inline ni componentes que dependan de JavaScript. |
| Tipografía Inter | Se carga desde Google Fonts con los pesos 400, 500, 600 y 700. |
| Mobile-first | La regla base sirve para pantallas pequeñas; los cambios de layout empiezan desde 700 px y 900 px. |
| Accesibilidad | Hay enlace para saltar al contenido, labels accesibles, foco visible, contraste, navegación por anclas y FAQ nativa con details. |
| Hero con correo | Los dos formularios usan input de email, required y autocomplete. La validación de formato la realiza HTML. |
| Testimonios sin carrusel JS | Se muestran tres tarjetas y tres indicadores que llevan por ancla a cada una. |

## Mapa de archivos

    plantilla-valhalla/
    ├── css/
    │   └── styles.css   estilos y responsive
         └── Index.html       estructura y contenido
    └── README.md        guía, comprobaciones y decisiones

Si añades fotografías, crea la carpeta assets/img. Conserva las rutas relativas y usa nombres sencillos, por ejemplo assets/img/equipo-auditando.jpg.

## Explicación de index.html

### Cabecera

La cabecera contiene la marca y una navegación de enlaces internos. En móvil no se oculta con un menú que necesite JavaScript: se permite desplazamiento horizontal. Esto mantiene todos los destinos disponibles para teclado, ratón y pantalla táctil.

### Hero

El hero es la primera impresión visual. Tiene una etiqueta corta, un único h1, texto de apoyo y un formulario. La primera parte del título usa una etiqueta span únicamente para aplicar el color de acento; el h1 sigue siendo un solo encabezado para lectores de pantalla.

### Nosotros

La sección about usa dos columnas cuando hay espacio: texto y visual. En móvil se apilan. El bloque code-visual es un marcador hecho con CSS, de modo que no depende de una imagen externa. Si lo sustituyes por una imagen, usa figure, img y un alt que describa su contenido.

### Servicios

La lista de servicios se implementa como ul porque contiene elementos del mismo tipo. Cada item lleva un h3 y un párrafo. Los símbolos decorativos tienen aria-hidden para que no se lean como contenido.

### Preguntas frecuentes

Cada pregunta usa details y summary. Es HTML nativo: se abre y cierra con teclado sin escribir JavaScript. No fuerces todas las preguntas abiertas; deja que la persona usuaria controle qué respuesta lee.

### Boletín

El segundo formulario repite el patrón accesible del hero. Por no existir backend, al enviarlo solo navega a una zona de la misma página. No prometas una suscripción real hasta que exista un servicio que reciba los datos.

### Testimonios y pie

Cada testimonio es un article independiente. Los tres enlaces circulares son indicadores estáticos y llevan a cada tarjeta mediante su id. El pie agrupa enlaces secundarios y el retorno a inicio.

## Explicación de styles.css

### Tokens

Las variables dentro de :root evitan repetir colores, radios y sombras. Cuando el color acento cambia en una variable, botones, iconos, foco y etiquetas conservan el mismo lenguaje visual. Esta es una razón clara para defender el uso de variables CSS.

### Layout

La clase container limita el ancho de lectura y añade margen lateral. Grid se utiliza en secciones con columnas o tarjetas porque define filas y columnas. Flexbox se usa en navegación, botones, formularios y pie porque ahí solo importa una dirección principal.

### Responsive

La hoja empieza con una columna, tamaños de texto fluidos mediante clamp y formularios que se encogen. A 700 px se activan las dos columnas y el grid de tres tarjetas; a 900 px se refinan el hero y la ilustración. Comprueba que ninguna decisión dependa de un ancho fijo.

### Estados

Los enlaces cambian de color al pasar el cursor y todos los controles muestran foco con :focus-visible. Es importante no quitar el outline: quien navega con teclado necesita saber dónde está.

## Lista de comprobación antes de entregar

- [ ] Cambié los datos de ejemplo por mis datos reales cuando corresponda.
- [ ] Revisé cada enlace, incluido Volver arriba.
- [ ] Probé 375 px, 700 px, 900 px y 1440 px.
- [ ] Probé la navegación con Tab y Enter.
- [ ] Revisé contraste, textos alternativos de imágenes y jerarquía de encabezados.
- [ ] Validé el HTML con el validador W3C y corregí los errores.
- [ ] Tomé capturas móvil y escritorio.
- [ ] Añadí al README de mi repositorio enlaces reales a GitHub y GitHub Pages.
- [ ] Escribí con mis palabras tres decisiones técnicas y los retos que encontré.
- [ ] Documenté de forma honesta cualquier uso de asistencia permitido por la prueba.

## Guion breve para defender tu solución

1. Primero estructuré el contenido con elementos semánticos; por eso cada región de la página es comprensible sin ver el diseño.
2. Definí los tokens de color, tipografía y radios para no repetir valores y mantener consistencia.
3. Construí el layout desde móvil usando Grid y Flexbox, y amplié las columnas solo cuando había espacio.
4. Evité JavaScript usando anclas para navegación e indicadores, y details para las preguntas frecuentes.
5. Comprobé foco, teclado, tamaños de pantalla y validación HTML antes de publicar.
