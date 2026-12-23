# NEXORA DIGIT — Sitio web institucional

Sitio web estático, adaptable a celulares, tabletas y computadoras. Está construido con HTML, CSS y JavaScript puro; no necesita instalar paquetes ni ejecutar un servidor para publicarse.

## Vista previa local

1. Descomprime la carpeta del proyecto.
2. Abre `index.html` en tu navegador.
3. Para editar el sitio, abre la carpeta completa en Visual Studio Code.

## Dónde colocar tu logotipo

1. Abre la carpeta `assets`.
2. Copia tu imagen del logotipo dentro de esa carpeta.
3. Renombra el archivo exactamente como **`logo.png`**.
4. El resultado debe ser `assets/logo.png`.

Se recomienda una imagen PNG transparente, cuadrada y de buena resolución. También puedes usar JPG o WebP, pero si cambias la extensión deberás cambiar `assets/logo.png` en los dos lugares donde aparece en `index.html`.

Si todavía no agregas el logotipo, el sitio mostrará una marca provisional con la letra N.

## Datos de contacto

El número de WhatsApp está configurado como `+52 767 103 3923` en los botones y enlaces de contacto. Para cambiarlo en el futuro, busca `527671033923` en `index.html` y reemplázalo por el nuevo número internacional, sin espacios ni el signo `+`.

## Personalizar el contenido

- Textos, títulos, servicios y preguntas: `index.html`.
- Colores, tipografía, espaciado y diseño adaptable: `styles.css`.
- Menú móvil, animaciones de entrada y año automático: `script.js`.
- Ícono de pestaña y vista previa social: carpeta `assets`.

Los dos ejemplos de la sección Proyectos están identificados como conceptos demostrativos para no presentarlos como trabajos reales de clientes.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub, por ejemplo `nexora-digit`.
2. Descomprime este proyecto en tu computadora.
3. En GitHub, abre el repositorio y selecciona **Add file → Upload files**.
4. Arrastra el contenido de esta carpeta (incluida la carpeta `assets`) y confirma con **Commit changes**.
5. En el repositorio, entra a **Settings → Pages**.
6. En **Build and deployment**, selecciona **Deploy from a branch**.
7. Elige la rama `main` y la carpeta `/ (root)`, guarda los cambios.
8. GitHub mostrará la dirección pública de tu sitio en esa misma sección.

No subas la carpeta `.git` si estás usando la carga de archivos desde el navegador; no es necesaria para publicar.

## Antes de anunciar el sitio

- Agrega tu logotipo en `assets/logo.png`.
- Abre la página desde un celular y comprueba los enlaces de WhatsApp.
- Revisa que los servicios anunciados sean los que puedes entregar.
- Define por escrito el alcance, el precio, los tiempos, las revisiones y los costos de dominio/alojamiento para cada cliente.

## Tecnología

- HTML5 semántico
- CSS moderno con diseño responsive
- JavaScript vanilla
- Sin dependencias de ejecución ni backend
