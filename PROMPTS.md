**Prompt:**
chat estoy realizando una prueba tecnica y necesito que me expliques en un lenguaje mas facil de entender toda la informacion de lo que debo hacer con la landing page que me estan pidiendo. Asi puedo entender mejor el flujo de trabajo que debo seguir para realizarla lo mas rapido que pueda ya que tengo un tiempo limitado (En este prompt adjunte el archivo de la prueba)

**Respuesta:**

# Guía para desarrollar tu prueba técnica – Vortiq Systems

Ya revisé las 10 páginas de tu prueba técnica, incluyendo las imágenes del diseño que debes replicar.

Te voy a explicar todo como si estuviéramos organizando el trabajo antes de empezar a programar. La idea es que entiendas **qué debes construir, qué herramientas utilizar, qué es obligatorio, qué es opcional y en qué orden hacerlo para no perder tiempo.**

Mi recomendación inicial: no empieces escribiendo CSS todavía. Primero entiende la estructura y organiza el trabajo.

# 1. ¿Qué te están pidiendo realmente?

Debes construir una landing page para una empresa que audita software.

Una landing page es simplemente una página web que presenta una empresa, explica sus servicios y busca que los visitantes realicen alguna acción.

En este caso, debes construir una página con estas características:

- Una sola página HTML (`index.html`).
- Estilos propios con CSS.
- Diseño adaptable a celulares, tablets y computadores.
- Navegación entre secciones de la misma página.
- Formularios de correo.
- Preguntas frecuentes.
- Testimonios de clientes.
- Publicación en GitHub Pages.

**Importante:** el documento establece que la marca debe aparecer como Vortiq Systems en toda la entrega, incluyendo README y commits. Prueba Tecnica.pdf

# 2. ¿Cómo debe estar organizada tu landing page?

Esta es probablemente la parte más importante. Necesitas construir siete secciones principales.

Te las explico en el orden en que aparecerán en tu página.

## 1. Header (encabezado)

Es la parte superior de la página.

Debe contener:

- Logo de Vortiq Systems.
- Inicio.
- Nosotros.
- Servicios.
- Preguntas.
- Testimonios.

Cada elemento del menú debe llevar a una sección específica.

Por ejemplo:

```html
<a href="#about">Nosotros</a>
```

Esto significa que cuando alguien haga clic en Nosotros, el navegador lo llevará a la sección que tenga:

```html
<section id="about"></section>
```

No necesitas crear diferentes archivos HTML.

## 2. Hero (presentación principal)

Es la primera sección grande que ve el visitante.

Debe tener:

**Título:**
"Soluciones inteligentes para hacer crecer tu negocio en línea".

La primera parte del título debe ir en naranja y la segunda en blanco.

**Descripción:**

"Auditamos tu código, detectamos riesgos antes de que lleguen a producción y te ayudamos a lanzar software confiable."

**Formulario:**

- Campo para introducir el correo electrónico.
- Botón Suscribirme.

Visualmente, esta sección debe llamar la atención. Es la presentación de la empresa.

## 3. Nosotros (About)

Aquí explicas quién es la empresa y qué hace.

Debe tener:

- Una pequeña etiqueta que diga Nosotros.
- Título: "El mejor lugar para auditar tu software".
- Descripción de la empresa.
- Botón "Conoce más".
- Imagen de una persona programando.

El botón debe llevar a la sección de servicios.

## 4. Cómo funciona (Services)

Esta sección explica cómo trabaja la empresa.

Tiene un título:

"Acompañamos a equipos en toda Latinoamérica".

Una descripción y tres servicios:

| Servicio       | ¿Qué significa?                                                     |
| -------------- | ------------------------------------------------------------------- |
| Publicación    | Revisar y publicar versiones del software con controles de calidad. |
| Analítica      | Medir el rendimiento de las aplicaciones.                           |
| Acompañamiento | Asignar un auditor que ayude a resolver problemas.                  |

Mi recomendación visual: utiliza tres tarjetas, una para cada servicio.

## 5. Preguntas frecuentes (FAQ) + Boletín

Aquí tienes dos elementos que debes organizar en una misma sección.

**Preguntas frecuentes:**

1. ¿Cómo me registro en el servicio?
2. ¿Qué debo preparar antes de empezar?
3. ¿Mi empresa necesita un equipo técnico propio?

Cada pregunta debe mostrar su respectiva respuesta.

Puedes utilizar la etiqueta HTML `<details>` junto con `<summary>` para crear preguntas desplegables sin JavaScript.

Ejemplo:

```html
<details>
  <summary>¿Cómo me registro?</summary>
  <p>Déjanos tu correo y un asesor te contactará.</p>
</details>
```

Al hacer clic en la pregunta, aparece la respuesta.

**Boletín:**

A la derecha de las preguntas, siguiendo el diseño de referencia, debes colocar:

- Título: ¿Cómo podemos ayudarte?
- Descripción.
- Campo para correo.
- Botón Suscribirme.

## 6. Testimonios

Esta sección muestra las opiniones de tres clientes.

Debes crear tres tarjetas con:

- Nombre.
- Cargo.
- Fotografía o avatar.
- Opinión del cliente.

Los clientes son:

- Amelia Ortiz.
- Jacobo Restrepo.
- Mariana Quintero.

**Un detalle importante:** el documento indica que no puedes utilizar JavaScript para crear un carrusel. En su lugar, debes colocar tres indicadores circulares que permitan navegar entre los testimonios mediante enlaces internos. Prueba Tecnica.pdf

## 7. Footer (pie de página)

Es la parte inferior.

Debe contener:

- Copyright: © 2026 Vortiq Systems.
- Enlace a Nosotros.
- Enlace a Servicios.
- Enlace a Testimonios.
- Botón Volver arriba.

---

# 3. ¿Qué diseño debes utilizar?

En las páginas 9 y 10 del PDF tienes las imágenes de referencia.

La estética es oscura, moderna y minimalista.

El diseño utiliza:

- Fondo oscuro.
- Tarjetas ligeramente más claras.
- Texto blanco.
- Títulos destacados.
- Botones redondeados.
- Espaciados amplios.
- Imágenes relacionadas con programación y tecnología.

Hay algo que debes tener presente: el documento incluye una actualización de marca que cambia el color de acento original.

Por tanto, debes utilizar naranja en lugar de verde lima.

### Colores obligatorios

| Variable CSS        | Color     | Uso                   |
| ------------------- | --------- | --------------------- |
| `--color-bg`        | `#0D121C` | Fondo general         |
| `--color-surface`   | `#1C2333` | Tarjetas              |
| `--color-footer`    | `#1E293B` | Footer                |
| `--color-accent`    | `#FF7A1A` | Botones y destacados  |
| `--color-text`      | `#FFFFFF` | Texto principal       |
| `--color-muted`     | `#8A93A6` | Texto secundario      |
| `--color-on-accent` | `#0D121C` | Texto sobre naranja   |
| `--color-error`     | `#FF6B6B` | Errores de formulario |

**Tipografía:** Inter, desde Google Fonts, con pesos 400, 500, 600 y 700.

También debes utilizar:

- Bordes redondeados de 999px para botones e inputs.
- Bordes redondeados de 24px para tarjetas e imágenes.

Prueba Tecnica.pdf

# 4. ¿Cómo debes organizar tu proyecto?

El documento propone esta estructura:

```text
vortiq-systems/
│
├── index.html
│
├── css/
│   └── styles.css
│
├── assets/
│   ├── img/
│   └── icons/
│
├── README.md
│
└── PROMPTS.md
```

Te explico para qué sirve cada archivo:

| Archivo         | Función                                           |
| --------------- | ------------------------------------------------- |
| `index.html`    | Toda la estructura y contenido de la landing.     |
| `styles.css`    | Todos los estilos y diseños propios.              |
| `assets/img/`   | Fotografías e imágenes.                           |
| `assets/icons/` | Iconos SVG.                                       |
| `README.md`     | Documentación del proyecto.                       |
| `PROMPTS.md`    | Documentación del uso de inteligencia artificial. |

No necesitas crear archivos JavaScript para el proyecto si sigues la regla de cero JavaScript.

# 5. ¿Qué conocimientos de HTML y CSS debes aplicar?

Aquí es donde debes demostrar que sabes programar frontend.

### HTML semántico

No debes construir toda la página utilizando `<div>`.

Debes utilizar etiquetas que representen correctamente cada contenido:

| Etiqueta    | Para qué utilizarla                                 |
| ----------- | --------------------------------------------------- |
| `<header>`  | Encabezado y navegación.                            |
| `<nav>`     | Menú de navegación.                                 |
| `<main>`    | Contenido principal.                                |
| `<section>` | Cada sección de la landing.                         |
| `<article>` | Tarjetas de testimonios o servicios independientes. |
| `<form>`    | Formularios de correo.                              |
| `<footer>`  | Pie de página.                                      |

Por ejemplo:

```html
<header>
  <nav>
    <!-- Navegación -->
  </nav>
</header>

<main>
  <section id="home">
    <!-- Hero -->
  </section>

  <section id="about">
    <!-- Nosotros -->
  </section>

  <section id="services">
    <!-- Servicios -->
  </section>
</main>

<footer>
  <!-- Pie de página -->
</footer>
```

También debes utilizar una jerarquía correcta de títulos: un `<h1>` principal y después `<h2>` y `<h3>` según corresponda.

### CSS: Flexbox y Grid

No basta con que la página se vea bonita. Debes demostrar que sabes organizar elementos.

Te recomiendo esta distribución:

| Sección             | Herramienta recomendada |
| ------------------- | ----------------------- |
| Header              | Flexbox                 |
| Hero                | Flexbox                 |
| Nosotros            | Grid                    |
| Servicios           | Grid                    |
| Preguntas y boletín | Grid                    |
| Testimonios         | Grid o Flexbox          |
| Footer              | Flexbox                 |

¿Por qué?

- **Flexbox:** cuando necesitas organizar elementos en una fila o columna.
- **Grid:** cuando necesitas distribuir elementos en varias columnas y filas.

### Variables CSS

En lugar de escribir los colores manualmente en todo el documento, debes declararlos una sola vez.

En tu `styles.css`:

```css
:root {
  --color-bg: #0d121c;
  --color-surface: #1c2333;
  --color-footer: #1e293b;
  --color-accent: #ff7a1a;
  --color-text: #ffffff;
  --color-muted: #8a93a6;
  --color-on-accent: #0d121c;
  --color-error: #ff6b6b;
}
```

Después puedes utilizarlos así:

```css
body {
  background-color: var(--color-bg);
  color: var(--color-text);
}

button {
  background-color: var(--color-accent);
}
```

Esto facilita muchísimo el mantenimiento.

# 6. Responsive: que funcione en todos los dispositivos

Este apartado vale 20 puntos, así que no lo puedes dejar para el final.

El documento establece que debes trabajar con un enfoque llamado **Mobile First**.

¿Qué significa?

Primero diseñas la página para celulares y después adaptas el diseño para pantallas más grandes.

Por ejemplo:

En celular:

- Los servicios aparecen uno debajo del otro.
- Las tarjetas ocupan todo el ancho disponible.
- El menú debe adaptarse.
- Los formularios deben ocupar el espacio disponible.

En escritorio:

- Los servicios aparecen en tres columnas.
- Nosotros puede tener texto a la izquierda e imagen a la derecha.
- Las preguntas frecuentes y el boletín pueden aparecer lado a lado.
- Los testimonios pueden organizarse horizontalmente.

La prueba también establece un breakpoint obligatorio de `913px`.

Ejemplo:

```css
/* Estilos para celulares */

.services-container {
  display: grid;
  grid-template-columns: 1fr;
}

/* Estilos para pantallas grandes */

@media (min-width: 913px) {
  .services-container {
    grid-template-columns: repeat(3, 1fr);
  }
}
```

**Importante:** no utilices breakpoints de 768px ni 1024px en tus media queries.

---

# 7. Git y GitHub: cómo debes trabajar

Esto representa 20 puntos de la evaluación.

No quieren que simplemente subas todos los archivos al repositorio al terminar. Quieren observar cómo desarrollaste el proyecto.

Debes utilizar:

- Ramas.
- Commits convencionales.
- Pull Requests.
- GitHub Pages.

Te recomiendo este flujo:

**1. Crear el repositorio**

Nombre:

`vortiq-systems-landing-tu-nombre-tu-apellido`

Debe ser público.

**2. Crear una rama de desarrollo**

Por ejemplo:

```bash
git checkout -b feature/html-structure
```

**3. Crear commits**

Los commits deben describir qué hiciste.

Ejemplos:

```bash
git add .
git commit -m "feat: create semantic HTML structure"
```

```bash
git commit -m "style: add landing page base styles"
```

```bash
git commit -m "feat: implement responsive layout"
```

**4. Crear Pull Requests**

Cuando termines una funcionalidad, subes la rama a GitHub y creas un Pull Request para integrarla en `main`.

**5. Publicar con GitHub Pages**

En GitHub debes entrar a:

Settings → Pages → Deploy from a branch → main → / (root).

Después tendrás un enlace público a tu landing.

Recuerda que el último commit integrado en `main` debe realizarse antes de que termine el tiempo de la prueba.

Prueba Tecnica.pdf

# 8. Los puntos extra: ¿vale la pena hacerlos?

Hay dos puntos adicionales que puedes conseguir.

### Plus A: Tailwind CSS o Bootstrap (+10 puntos)

Debes agregar una sección adicional llamada **Precios**.

Tiene tres planes:

| Plan    |      Precio |
| ------- | ----------: |
| Básico  |  40 USD/mes |
| Pro     |  70 USD/mes |
| Empresa | 110 USD/mes |

Cada tarjeta debe tener tres beneficios y un botón que lleve a las preguntas frecuentes (`#faq`).

Puedes construir esta sección utilizando Tailwind CSS v3 o Bootstrap 5.3 desde CDN.

Como ya estás practicando Tailwind, puedes aprovechar ese conocimiento.

Pero recuerda: Tailwind solamente debe utilizarse para la sección de precios. El resto de la landing debe construirse con CSS propio.

### Plus B: Documentación de IA (+5 puntos)

Debes crear `PROMPTS.md`.

Allí documentas entre 3 y 5 prompts que hayas utilizado durante la prueba.

Por cada uno debes explicar:

- Para qué utilizaste la IA.
- Qué prompt escribiste.
- Qué respuesta recibiste.
- Qué decidiste conservar o modificar.
- Qué errores encontraste y cómo los identificaste.

No necesitas delegar la construcción de la página a una IA.

---

# 9. ¡Cuidado! Hay algunas contradicciones en el documento

Quiero advertirte de algo antes de que empieces.

Encontré instrucciones que se contradicen entre sí:

1. En la página 2 se prohíbe JavaScript, pero en la página 5 se solicita crear `js/main.js` para el menú y los testimonios.
2. En la página 2 aparece una excepción para utilizar Foundation 6.8.1, pero después se indica que el CSS principal debe ser propio.
3. En la página 6 se indica que no debes utilizar npm, pero más adelante aparecen instrucciones para instalar Tailwind o Bootstrap mediante npm.
4. En la página 6 también aparecen instrucciones para utilizar JavaScript de Bootstrap, aunque anteriormente se prohíbe.

Mi recomendación es que, si tienes acceso al evaluador, aclares estas contradicciones. Mientras tanto, prioriza la regla general de cero JavaScript y la construcción con HTML y CSS. Para el Plus A, utiliza el CDN, no npm.

Hay otro detalle: el README solicita una declaración de cumplimiento de una norma denominada ISO-7Q, pero el documento no explica sus requisitos. No afirmes un cumplimiento real que no hayas podido verificar.

# 10. ¿Cómo distribuiría las 4 horas?

Esta es la parte que más quiero que tengas presente.

La evaluación tiene 100 puntos obligatorios y 15 adicionales.

| Apartado             | Puntos |
| -------------------- | -----: |
| Git y GitHub         |     20 |
| HTML y accesibilidad |     25 |
| CSS y diseño         |     25 |
| Responsive           |     20 |
| README               |     10 |
| Tailwind o Bootstrap |    +10 |
| IA                   |     +5 |

Se aprueba con 70 puntos en el bloque obligatorio. Los puntos adicionales solamente cuentan si consigues al menos 60 puntos en el bloque principal. Prueba Tecnica.pdf

Por eso, mi estrategia sería:

| Tiempo      | Actividad                       |
| ----------- | ------------------------------- |
| 0:00 - 0:15 | Repositorio y estructura        |
| 0:15 - 0:55 | HTML completo                   |
| 0:55 - 2:15 | CSS de todas las secciones      |
| 2:15 - 3:00 | Responsive y ajustes visuales   |
| 3:00 - 3:25 | Plus A y Plus B                 |
| 3:25 - 4:00 | GitHub Pages, README y revisión |

No sacrifiques la landing principal por conseguir los puntos adicionales.

---

# 11. Mi recomendación: este es el orden en el que vamos a trabajar

Para evitar que pierdas tiempo saltando de HTML a CSS y después regresando a modificar la estructura, te propongo este flujo:

**FASE 1. Preparación**

- Crear repositorio.
- Clonar en VS Code.
- Crear carpetas y archivos.
- Configurar Google Fonts.
- Configurar CSS y variables.

**FASE 2. HTML**

- Crear el header.
- Crear el hero.
- Crear nosotros.
- Crear servicios.
- Crear FAQ y boletín.
- Crear testimonios.
- Crear footer.

En esta fase nos concentramos exclusivamente en que toda la estructura esté completa.

**FASE 3. CSS**

- Configurar estilos generales.
- Diseñar header y hero.
- Diseñar las tarjetas.
- Diseñar las demás secciones.
- Aplicar colores, tipografía, espaciados y bordes.

**FASE 4. Responsive**

- Adaptar el menú.
- Organizar las tarjetas.
- Ajustar imágenes.
- Corregir tamaños y espacios.
- Probar en celular y escritorio.

**FASE 5. Entrega**

- Implementar los puntos adicionales si hay tiempo.
- Crear README.
- Crear PROMPTS.md.
- Validar HTML.
- Crear Pull Requests.
- Publicar en GitHub Pages.

---

## Mi consejo final

Hay algo que quiero que evites: intentar hacer cada sección perfecta desde el principio.

En una prueba de cuatro horas, es mucho mejor tener las siete secciones completas y bien estructuradas, con un diseño consistente y responsive, que tener un hero espectacular y cuatro secciones sin terminar.

**Primero estructura, después diseño, luego responsive y finalmente detalles.**

Y una última cosa: quiero que entiendas lo que estás escribiendo. Si utilizamos Grid, Flexbox, variables o etiquetas semánticas, te explicaré brevemente por qué las utilizamos para que puedas defender tu código si te hacen preguntas.

Así no solamente entregarás una landing page: demostrarás que sabes cómo construirla.

**Prompt:**
listo, ahora ayudame con una estructura inicial de esta pagina con el html, ya copie los estilos que me recomendaste para las variables reutilizables en el css con el root, body y button. Ademas necesito que me expliques porque llamaste --color muted, on accent y error; estos colores cuando debo utilizarlos y para que?

**Respuesta:**

¡Vamos a empezar con la estructura! Esta es una de las partes más importantes porque, si organizamos bien el HTML desde el principio, después será mucho más fácil trabajar con CSS.

Primero te voy a explicar los tres colores que te generan dudas y después construiremos el HTML de Vortiq Systems.

# 1. Entendamos los colores que faltan

En CSS utilizamos variables para no tener que escribir los mismos valores repetidamente.

Ya tienes estas variables:

```css
:root {
  --color-bg: #0d121c;
  --color-surface: #1c2333;
  --color-footer: #1e293b;
  --color-accent: #ff7a1a;
  --color-text: #ffffff;
  --color-muted: #8a93a6;
  --color-on-accent: #0d121c;
  --color-error: #ff6b6b;
}
```

Las tres últimas variables tienen funciones específicas.

### 1. `--color-muted`

Significa color atenuado o secundario.

Se utiliza para textos que no necesitan llamar tanto la atención como los títulos o el contenido principal.

Por ejemplo:

- Descripciones debajo de los títulos.
- Información complementaria.
- Textos secundarios de las tarjetas.
- Fechas o información adicional.

Ejemplo:

```css
p {
  color: var(--color-muted);
}
```

**¿Por qué?**

Imagina que tienes un título blanco y debajo una descripción. Si ambos tienen exactamente el mismo color, visualmente compiten por la atención.

Con `muted` consigues establecer una jerarquía visual.

### 2. `--color-on-accent`

Esta es especialmente interesante.

Significa literalmente: color que se utiliza encima del color de acento.

Recuerda que nuestro color de acento es naranja:

```css
--color-accent: #ff7a1a;
```

Pero necesitamos otro color para que el texto dentro de los botones se pueda leer correctamente.

Por eso tenemos:

```css
--color-on-accent: #0d121c;
```

Ejemplo:

```css
button {
  background-color: var(--color-accent);
  color: var(--color-on-accent);
}
```

El resultado será un botón naranja con texto oscuro.

**La idea es que los colores tengan suficiente contraste para facilitar la lectura.**

### 3. `--color-error`

Este color representa errores.

En tu landing page debes utilizarlo principalmente cuando un usuario introduzca un correo electrónico incorrecto.

Por ejemplo:

```css
input:invalid:not(:placeholder-shown) {
  border: 1px solid var(--color-error);
}
```

Esto permite mostrar un borde rojo cuando el correo no cumple con el formato esperado, siempre que el campo ya tenga contenido.

También puedes utilizarlo para:

- Mensajes de error.
- Indicadores de campos incorrectos.
- Estados de validación.

**En resumen:**

| Variable    | Función                | Ejemplo         |
| ----------- | ---------------------- | --------------- |
| `muted`     | Información secundaria | Descripciones   |
| `on-accent` | Texto sobre naranja    | Botones         |
| `error`     | Indicar errores        | Correo inválido |

Estos nombres no son palabras reservadas de CSS. Son nombres que elegimos para identificar fácilmente la función de cada color.

---

# 2. Construyamos la estructura HTML

Según tu prueba, tenemos siete secciones principales:

1. Header.
2. Hero.
3. Nosotros.
4. Servicios.
5. Preguntas frecuentes y boletín.
6. Testimonios.
7. Footer.

Vamos a utilizar HTML semántico, es decir, etiquetas que describen qué representa cada parte del contenido.

Te propongo esta estructura inicial:

### Código para `index.html`

Copia esta estructura. Está organizada para que después podamos diseñar cada sección sin tener que reorganizar todo el documento.

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />

    <title>Vortiq Systems | Software confiable</title>

    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap"
      rel="stylesheet"
    />

    <!-- CSS propio -->
    <link rel="stylesheet" href="css/styles.css" />
  </head>

  <body data-build="r1107">
    <div class="kx-shell-07">
      <!-- HEADER -->
      <header class="header" id="home">
        <nav class="navbar" aria-label="Navegación principal">
          <a href="#home" class="logo"> Vortiq Systems </a>

          <ul class="nav-links">
            <li><a href="#home">Inicio</a></li>
            <li><a href="#about">Nosotros</a></li>
            <li><a href="#services">Servicios</a></li>
            <li><a href="#faq">Preguntas</a></li>
            <li><a href="#testimonials">Testimonios</a></li>
          </ul>
        </nav>
      </header>

      <!-- CONTENIDO PRINCIPAL -->
      <main>
        <!-- HERO -->
        <section class="hero">
          <div class="hero-content">
            <h1>
              <span>Soluciones inteligentes para hacer crecer</span>
              tu negocio en línea
            </h1>

            <p>
              Auditamos tu código, detectamos riesgos antes de que lleguen a
              producción y te ayudamos a lanzar software confiable.
            </p>

            <form class="hero-form">
              <label for="hero-email">Correo electrónico</label>

              <input
                type="email"
                id="hero-email"
                name="email"
                placeholder="Ingresa tu correo"
                required
              />

              <button type="submit">Suscribirme</button>
            </form>
          </div>
        </section>

        <!-- ABOUT -->
        <section class="about" id="about">
          <div class="about-content">
            <span class="section-label">Nosotros</span>

            <h2>El mejor lugar para auditar tu software</h2>

            <p>
              Combinamos revisiones humanas y herramientas automáticas para
              encontrar errores, vulnerabilidades y deuda técnica. Te entregamos
              un reporte claro, con prioridades y pasos concretos para corregir.
            </p>

            <a href="#services" class="about-link"> Conoce más → </a>
          </div>

          <div class="about-image">
            <img
              src="assets/img/programmer.jpg"
              alt="Persona trabajando en programación"
            />
          </div>
        </section>

        <!-- SERVICES -->
        <section class="services" id="services">
          <div class="section-heading">
            <span class="section-label">Cómo funciona</span>

            <h2>Acompañamos a equipos en toda Latinoamérica</h2>

            <p>
              Startups, agencias y áreas de TI confían en nosotros para mantener
              su software sano mientras crecen.
            </p>
          </div>

          <div class="services-container">
            <article class="service-card">
              <h3>Publicación</h3>

              <p>
                Planea, revisa y publica cada versión con controles de calidad
                automáticos.
              </p>
            </article>

            <article class="service-card">
              <h3>Analítica</h3>

              <p>
                Mide el rendimiento de tu aplicación y recibe reportes fáciles
                de entender.
              </p>
            </article>

            <article class="service-card">
              <h3>Acompañamiento</h3>

              <p>
                Un auditor asignado resuelve tus dudas y revisa contigo cada
                hallazgo.
              </p>
            </article>
          </div>
        </section>

        <!-- FAQ + NEWSLETTER -->
        <section class="faq-newsletter" id="faq">
          <div class="faq-content">
            <span class="section-label"> Preguntas frecuentes </span>

            <h2>Resolvemos tus dudas</h2>

            <details>
              <summary>¿Cómo me registro en el servicio?</summary>

              <p>
                Déjanos tu correo y un asesor te contactará en menos de 24
                horas.
              </p>
            </details>

            <details>
              <summary>¿Qué debo preparar antes de empezar?</summary>

              <p>
                Acceso de lectura a tu repositorio y una breve descripción de tu
                producto.
              </p>
            </details>

            <details>
              <summary>¿Mi empresa necesita un equipo técnico propio?</summary>

              <p>
                No. Nuestro reporte está pensado para que cualquier persona del
                negocio entienda las prioridades.
              </p>
            </details>
          </div>

          <div class="newsletter-content">
            <h2>¿Cómo podemos ayudarte?</h2>

            <p>
              Suscríbete a nuestro boletín y recibe novedades sobre seguridad y
              buenas prácticas.
            </p>

            <form class="newsletter-form">
              <label for="newsletter-email"> Correo electrónico </label>

              <input
                type="email"
                id="newsletter-email"
                name="email"
                placeholder="Ingresa tu correo"
                required
              />

              <button type="submit">Suscribirme</button>
            </form>
          </div>
        </section>

        <!-- TESTIMONIALS -->
        <section class="testimonials" id="testimonials">
          <div class="section-heading">
            <span class="section-label">Testimonios</span>

            <h2>Lo que dicen nuestros clientes</h2>
          </div>

          <div class="testimonials-container">
            <article class="testimonial-card" id="testimonial-1">
              <div class="testimonial-user">
                <h3>Amelia Ortiz</h3>

                <span>Gerente general</span>
              </div>

              <p>
                Encontraron en una semana problemas que llevábamos meses sin
                ver. El reporte fue clarísimo.
              </p>
            </article>

            <article class="testimonial-card" id="testimonial-2">
              <div class="testimonial-user">
                <h3>Jacobo Restrepo</h3>

                <span>CTO</span>
              </div>

              <p>
                Su revisión nos ayudó a lanzar la nueva versión sin incidentes.
                Ahora auditamos cada trimestre.
              </p>
            </article>

            <article class="testimonial-card" id="testimonial-3">
              <div class="testimonial-user">
                <h3>Mariana Quintero</h3>

                <span>Líder de producto</span>
              </div>

              <p>
                Por fin un reporte técnico que todo el equipo entiende. Las
                prioridades quedaron claras desde el día uno.
              </p>
            </article>
          </div>

          <!-- Indicadores de navegación -->

          <div
            class="testimonial-indicators"
            aria-label="Navegación de testimonios"
          >
            <a href="#testimonial-1" aria-label="Ver testimonio de Amelia"></a>

            <a href="#testimonial-2" aria-label="Ver testimonio de Jacobo"></a>

            <a href="#testimonial-3" aria-label="Ver testimonio de Mariana"></a>
          </div>
        </section>
      </main>

      <!-- FOOTER -->
      <footer class="footer">
        <div class="footer-content">
          <p>© 2026 Vortiq Systems. Todos los derechos reservados.</p>

          <nav aria-label="Navegación del pie de página">
            <a href="#about">Nosotros</a>

            <a href="#services">Servicios</a>

            <a href="#testimonials">Testimonios</a>

            <a href="#home">Volver arriba ↑</a>
          </nav>
        </div>
      </footer>
    </div>
  </body>
</html>
```

---

# 3. ¿Por qué organicé el HTML de esta manera?

Quiero que entiendas algunas decisiones que tomé.

### A. ¿Por qué utilizamos `<main>`?

`<main>` identifica el contenido principal de la página.

El header y el footer son elementos que acompañan a la página, pero no representan su contenido central.

Por eso organizamos:

```html
<body>
  <header></header>

  <main>
    <section></section>
    <section></section>
    <section></section>
  </main>

  <footer></footer>
</body>
```

### B. ¿Por qué utilizamos `<section>`?

Porque estamos dividiendo nuestra página en diferentes áreas temáticas.

Por ejemplo:

```html
<section class="services" id="services"></section>
```

- `section`: indica que es una sección.
- `class="services"`: nos permite seleccionarla desde CSS.
- `id="services"`: permite navegar directamente hacia ella.

**Diferencia importante:** una clase puede repetirse en diferentes elementos, pero un ID debe ser único dentro del documento.

### C. ¿Por qué utilizamos `<article>` para las tarjetas?

Porque cada tarjeta representa contenido independiente.

Por ejemplo, el testimonio de Amelia tiene sentido por sí solo, independientemente de los otros testimonios.

Por eso es apropiado utilizar:

```html
<article class="testimonial-card"></article>
```

### D. ¿Por qué utilizamos `<details>` y `<summary>`?

Porque permiten crear preguntas desplegables sin JavaScript.

Es una solución especialmente útil para esta prueba, ya que tienes restricciones sobre el uso de JavaScript.

---

# 4. Algunas cosas que debes tener presentes

Hay cuatro detalles importantes antes de pasar al CSS:

**1. Los formularios todavía no envían información.**

Por ahora estamos construyendo su estructura visual y aplicando validación nativa de HTML. Para almacenar o enviar correos necesitarías un backend o servicio externo, que no forma parte de esta prueba.

**2. La imagen de Nosotros.**

Debes colocar una fotografía dentro de:

```text
assets/
└── img/
    └── programmer.jpg
```

**3. El carrusel de testimonios.**

Por ahora tenemos los enlaces y los identificadores. Después trabajaremos el comportamiento visual con CSS. Los enlaces permiten saltar a cada tarjeta, pero todavía no hemos implementado un carrusel deslizante.

**4. La estructura especial solicitada por la prueba.**

Incluí:

```html
<body data-build="r1107">
  <div class="kx-shell-07"></div>
</body>
```

No es una convención habitual de HTML. Es un requisito específico del documento que debes respetar.

---

# 5. ¿Qué hacemos ahora?

Mi recomendación es que todavía no agreguemos más HTML.

Primero quiero que hagas lo siguiente:

1. Copia la estructura en tu `index.html`.
2. Guarda los cambios.
3. Comprueba que todas las secciones aparezcan en el navegador.
4. Revisa que los enlaces del menú te lleven a sus respectivas secciones.

Después pasaremos a construir el CSS.

**Nuestro siguiente objetivo será conseguir que el Hero y el Header se parezcan a la referencia del PDF.** Empezaremos por ahí porque son los primeros elementos que verá quien evalúe tu landing.

Y recuerda: quiero que entiendas cada decisión que tomamos, no simplemente que copies código.




**PROMTP:**
creame una imagen llamativa para el proyecto teniendo en cuenta el contexto y de que se trata. Me gustan los diseños minimalistas

**RESPUESTA:**
Generated image 1

La imagen está pensada para la sección Nosotros de Vortiq Systems, aunque también podría funcionar como imagen principal del Hero.

La dirección visual combina:

```
Minimalismo tecnológico.
Fondo oscuro.
Iluminación naranja.
Auditoría y seguridad del software.
Estética profesional y moderna.
```

Para incorporarla al proyecto:

```
Guárdala dentro de assets/img/.
Puedes llamarla software-audit.png.
Enlázala desde tu HTML:
```

Mi recomendación: utiliza esta imagen en Nosotros y deja el Hero más limpio, con protagonismo para el título y el formulario. Así conseguirás una landing minimalista sin saturar la pantalla.




**PROMPT:**
Voy a dejar entonces esta en el hero pero quiero que me crees otra para el branding de la marca, para ponerla en el title y al lado de Vortiq systems en el nav


**RESPUESTA:**
Generated image 1

Te propongo este branding para Vortiq Systems: una identidad minimalista, tecnológica y profesional, utilizando el naranja oficial #FF7A1A como elemento distintivo.

Para integrarlo en tu proyecto:
1. Logo en la navegación

Guárdalo en:
assets/
└── img/
    └── vortiq-logo.png

En tu HTML:

<a href="#home" class="logo">
    <img src="assets/img/vortiq-logo.png" alt="Vortiq Systems">
</a>

2. Favicon (icono de la pestaña)

Te recomiendo utilizar únicamente el símbolo de la V, sin el texto, para que sea reconocible en tamaños pequeños.

Cuando tengas esa versión, guárdala como:
assets/img/favicon.png

Y agrega dentro de <head>:

<link rel="icon" type="image/png" href="assets/img/favicon.png">

Consejo de diseño: utiliza el logo completo en el navbar y el símbolo de la V como favicon. Así mantendrás una identidad visual consistente.



**PROMPT:**
pasame el Favicon entonces


**RESPUESTA:**
Generated image 1

Aquí tienes el favicon de Vortiq Systems, utilizando el símbolo V y el naranja oficial de la marca.

Guárdalo en:
assets/img/favicon.png

Y agrégalo dentro del <head> de tu HTML:

<link rel="icon" type="image/png" href="assets/img/favicon.png">

Así aparecerá el símbolo de Vortiq en la pestaña del navegador.



**PROMPT:**
creo quw ya quedo responsive, ahora me gustaria que se diferenciaran mas cada seccion de la otra, que el footer por ejemplo tenga un bg diferente y aplicar espacios entre las secciones ya qu eestan muy pegadas y no se diferencian bien. o dime si hay algo mas funcional por desarrollar primero. Ya se, falto que pidieeron hacer como un carrusel para las opiniones de las personas pero sin framework ni nada, que como propondriamos hacer eso


**RESPUESTA:**
¡Bien! Si ya tienes el responsive funcionando, estás entrando en la etapa de pulir la presentación y completar los requisitos que faltan.

Yo lo haría en este orden:

1. **Carrusel de testimonios:** completar el requisito funcional que falta.
2. **Separación visual de secciones:** mejorar fondos, espacios y jerarquía.
3. **Footer:** darle un fondo diferente y organizar mejor sus elementos.
4. **Revisión final:** comprobar responsive, enlaces, formularios, accesibilidad y validación HTML.

Sobre el carrusel, hay algo importante: **no necesitamos JavaScript ni frameworks** para proponer una solución que cumpla con la idea del ejercicio.

## 1. Primero: el carrusel de testimonios

Revisé nuevamente las instrucciones. Hay un detalle importante: el documento pide que, **sin JavaScript, las flechas de anterior/siguiente se reemplacen por tres indicadores circulares** que enlacen a `#testimonial-1`, `#testimonial-2` y `#testimonial-3`. 

Además, el documento tiene una contradicción: en las reglas generales prohíbe JavaScript, pero en el apartado responsive menciona crear `js/main.js`. Yo respetaría la regla general de cero JavaScript y haría el carrusel con HTML y CSS. 

### ¿Cómo lo construiría?

La idea es utilizar **CSS Scroll Snap**:

- Los testimonios se colocan horizontalmente.
- El usuario puede desplazarse entre ellos.
- Cada testimonio ocupa el espacio de una tarjeta.
- Los tres indicadores permiten saltar directamente a cada opinión.
- La transición de desplazamiento es suave.

Si tienes esta estructura:

```html
<section class="testimonials" id="testimonials">
    <h2>Lo que dicen nuestros clientes</h2>

    <div class="testimonials-container">
        <article class="testimonial-card" id="testimonial-1">
            <!-- Amelia Ortiz -->
        </article>

        <article class="testimonial-card" id="testimonial-2">
            <!-- Jacobo Restrepo -->
        </article>

        <article class="testimonial-card" id="testimonial-3">
            <!-- Mariana Quintero -->
        </article>
    </div>

    <div class="testimonial-indicators">
        <a href="#testimonial-1" aria-label="Ver testimonio de Amelia"></a>
        <a href="#testimonial-2" aria-label="Ver testimonio de Jacobo"></a>
        <a href="#testimonial-3" aria-label="Ver testimonio de Mariana"></a>
    </div>
</section>
```

Puedes construir el comportamiento con este CSS:

```css
.testimonials-container {
    display: flex;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    scroll-behavior: smooth;
    scrollbar-width: none;
}

.testimonial-card {
    flex: 0 0 100%;
    scroll-snap-align: start;
}

.testimonial-indicators {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin-top: 25px;
}

.testimonial-indicators a {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background-color: var(--color-muted);
}

.testimonial-indicators a:hover,
.testimonial-indicators a:focus-visible {
    background-color: var(--color-accent);
}
```

Esto permite desplazarse horizontalmente y saltar a cada testimonio mediante los indicadores. No es un carrusel automático, pero sí una solución navegable sin JavaScript.

**Antes de implementarlo**, quiero revisar cómo tienes actualmente tus testimonios para adaptar el código a tus clases y no dañar lo que ya funciona.

## 2. Diferenciar visualmente las secciones

Aquí sí podemos mejorar bastante la presentación.

Tu documento ya define un color específico para el footer:

- Fondo general: `#0D121C`.
- Tarjetas: `#1C2333`.
- Footer: `#1E293B`.

Aprovecharía esos colores para crear contraste sin introducir colores nuevos. Prueba Tecnica.pdf

Por ejemplo:

```css
section {
    padding-top: 80px;
    padding-bottom: 80px;
}

.footer {
    background-color: var(--color-footer);
    padding: 50px 24px;
}
```

También puedes utilizar fondos alternados para algunas secciones, siempre respetando la paleta.

## 3. ¿Qué desarrollaría después?

Mi orden sería:

| Prioridad | Tarea | Importancia |
|---|---|---|
| 1 | Carrusel de testimonios | Requisito pendiente |
| 2 | Espaciado y separación visual | Calidad del diseño |
| 3 | Footer | Completar diseño |
| 4 | Estados hover y focus-visible | Accesibilidad |
| 5 | Validación HTML y responsive | Revisión final |
| 6 | README, capturas y GitHub Pages | Entrega |

**Mi propuesta:** empecemos por los testimonios. Pásame el HTML y CSS que tienes actualmente para esa sección y construimos el carrusel sobre tu propio código. Después hacemos el acabado visual de toda la página.

(ESTE CSS NO LO APLIQUE PORQUE SE ME OLVIDO, APLIQUE EL OTRO QUE VA A ESTAR EN EL OTRO PROMPT)

**PROMPT**
NO TENGO NINGUN CSS CON TESTIMONIALS



**RESPUESTA:**
¡No pasa nada! Entonces vamos a crearlo desde cero. De hecho, es normal que todavía no tengas esos estilos si apenas estás construyendo la sección.

Agrega este bloque al final de tu `css/styles.css`:

### 1. Estilos generales de testimonios

```css
/* TESTIMONIALS */

.testimonials {
    padding: 80px 24px;
}

.testimonials-container {
    display: flex;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    scroll-behavior: smooth;
    gap: 20px;
    scrollbar-width: none;
}

.testimonial-card {
    flex: 0 0 100%;
    scroll-snap-align: start;
    background-color: var(--color-surface);
    padding: 30px;
    border-radius: 24px;
}

.testimonial-user {
    margin-bottom: 20px;
}

.testimonial-user h3 {
    color: var(--color-text);
}

.testimonial-user span {
    color: var(--color-muted);
}

.testimonial-card p {
    color: var(--color-text);
    line-height: 1.6;
}
```

### 2. Indicadores de navegación

```css
.testimonial-indicators {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin-top: 30px;
}

.testimonial-indicators a {
    display: block;
    width: 12px;
    height: 12px;
    border-radius: 50%;
    background-color: var(--color-muted);
    transition: background-color 0.3s ease;
}

.testimonial-indicators a:hover,
.testimonial-indicators a:focus-visible,
.testimonial-indicators a[aria-current="true"] {
    background-color: var(--color-accent);
}
```

### 3. Responsive

```css
@media (min-width: 913px) {
    .testimonials-container {
        gap: 24px;
    }

    .testimonial-card {
        flex: 0 0 calc((100% - 48px) / 3);
    }
}
```

**Una aclaración importante:** con estos estilos tendrás tres tarjetas visibles en escritorio y desplazamiento horizontal en móvil. Los indicadores enlazan a cada testimonio, aunque el indicador activo no cambiará automáticamente.

Vamos a probar primero esta versión. Si algo se desborda o las tarjetas no se comportan como esperamos, lo corregimos antes de seguir con el diseño visual.