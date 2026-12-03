# Clase 01: Entorno de Desarrollo, Vite, JSX y Primer Despliegue

## Objetivo

Configurar un entorno profesional de desarrollo frontend (Node.js, Git y Vite), comprender la arquitectura interna de una aplicación moderna en React, conocer los fundamentos de visibilidad web (**SEO** y **GEO**) y ejecutar por primera vez el ciclo completo de ingeniería de software: **desarrollo local, control de versiones en GitHub y despliegue continuo (CI/CD) en Vercel**, personalizando recursos estáticos, metadatos HTML y estructura visual en JSX.

---

## Tarea: Mi Primera Tarjeta de Presentación Digital

Para esta entrega semanal, construirás una **Landing Page o Tarjeta de Presentación Minimalista** en React basada en la **temática seleccionada durante la clase** (por ejemplo: *ficha de personaje de videojuego o anime, cartelera de película/festival de cine, menú de cafetería de especialidad, o portafolio de perfil profesional*).

### Requisitos obligatorios del entregable

1. **Limpieza y texto personalizado en JSX:** Eliminar por completo los textos, contadores y logotipos de la plantilla por defecto de Vite. Construir una estructura semántica en `App.jsx` con título principal (`<h1>`), subtítulo o categoría, y un párrafo descriptivo coherente con la temática elegida en clase.
2. **Integración de imagen:** Incorporar al menos una imagen representativa de la temática, importada correctamente desde `src/assets/` (o servida desde `public/`), con atributo `alt` descriptivo y controlada mediante CSS (sin desbordamientos ni deformaciones).
3. **Favicon (ícono de pestaña) y `<title>` personalizados:** Reemplazar el ícono de Vite (`vite.svg`) por un ícono propio acorde a la temática en `public/`, actualizar la etiqueta `<link rel="icon">` y cambiar el `<title>` de la pestaña en `index.html`.
4. **Control de versiones en GitHub:** Subir el proyecto a un repositorio público utilizando comandos de Git en terminal (no subida manual de archivos), manteniendo intacto el `.gitignore` y registrando al menos **2 commits descriptivos** siguiendo buenas prácticas.
5. **Despliegue en producción (Vercel):** Conectar el repositorio a Vercel y entregar la URL pública funcional donde se visualicen los últimos cambios realizados.

---

## Rúbrica de Evaluación (nota máxima: 5.0)

| Criterio | Excelente (1.0) | Aceptable (0.6) | Insuficiente (0.2) | No entrega (0.0) | Puntaje |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **1. Estructura y texto en JSX** | Código limpio y semántico en `App.jsx` (`main`, `h1`, `p`). Cero restos de la plantilla de Vite. Contenido 100% alineado a la temática de clase. | Personaliza el texto principal, pero deja etiquetas, imports o reglas CSS residuales de la plantilla base. | Mantiene casi intacta la interfaz original de Vite con cambios mínimos de texto. | No presenta código modificado. | **/ 1.0** |
| **2. Manejo de imagen y estilos** | Imagen nítida, bien proporcionada (`max-width`, `border-radius`), importada correctamente y con atributo `alt` descriptivo. | La imagen carga, pero se ve pixelada, desproporcionada, desborda la pantalla o carece de `alt`. | La imagen aparece rota en producción por usar rutas locales del PC (`C:/...`) o rutas mal escritas. | No incluye imagen. | **/ 1.0** |
| **3. Favicon y metadatos (`index.html`)** | Ícono personalizado visible en la pestaña del navegador en producción, atributo `type` correcto y `<title>` actualizado. | Cambia el archivo en `public/` o el `<title>`, pero el ícono sigue fallando o no se actualiza en `index.html`. | Sigue apareciendo el ícono original de Vite y el título `"Vite + React"`. | No modifica `index.html`. | **/ 1.0** |
| **4. Flujo Git y GitHub** | Repositorio público limpio (sin carpeta `node_modules`), con historial de al menos 2 commits claros (ej. `feat: add hero image`). | Repositorio público funcional, pero con un único commit genérico (`subiendo tarea` / `initial commit`). | Archivos subidos arrastrando carpetas en la web de GitHub sin usar Git en terminal. | No entrega enlace al repositorio. | **/ 1.0** |
| **5. Despliegue continuo en Vercel** | URL pública (`*.vercel.app`) carga sin errores (HTTP 200) y refleja exactamente el último commit de GitHub. | El enlace funciona, pero muestra una versión anterior por no haber hecho `git push` tras los últimos cambios. | El build falla en Vercel por errores de sintaxis/imports o el proyecto está privado sin acceso. | No entrega URL de despliegue. | **/ 1.0** |

---

## Dinámica de clase: "De 0 a Producción en 90 Minutos"

* **Duración sugerida:** 90 a 120 minutos
* **Modalidad:** Práctica guiada paso a paso + reto individual en aula

### Cronograma de la sesión

1. **Bloque 1: Calentamiento, fundamentos y elección de temática (15 min)**
   * Selección de la temática de la sesión (*cafetería de especialidad, cartelera de cine independiente, ficha de personaje o perfil profesional*).
   * Discusión rápida: por qué trabajar en **React + Vite** frente a **HTML, CSS y JS puro**, y cómo la estructura semántica impacta el **SEO** y el **GEO**.
2. **Bloque 2: Laboratorio guiado, entorno y anatomía del proyecto (20 min)**
   * Verificación de versiones de **Node.js**, **npm** y **Git** en terminal.
   * Creación del proyecto con Vite y recorrido archivo por archivo (`index.html`, `public/`, `src/assets/`, `main.jsx`, `App.jsx`).
3. **Bloque 3: Reto práctico, personalización en JSX (30 min)**
   * Reemplazo de favicon y `<title>` en `index.html`.
   * Carga de imagen representativa y maquetación limpia en `App.jsx` y `App.css`.
   * *Checkpoint en aula:* revisión rápida de pantallas para validar rutas de imágenes, uso de `className` y caché del favicon.
4. **Bloque 4: Control de versiones en GitHub y despliegue en Vercel (20 min)**
   * Inicialización de Git, commits semánticos (`chore:` y `feat:`) y vinculación remota.
   * Importación del repositorio en Vercel y publicación de la URL `*.vercel.app`.
5. **Bloque 5: Reto exprés de CI/CD y cierre (10 min)**
   * Prueba real de integración continua: realizar un ajuste visual rápido, ejecutar `git commit` + `git push` y comprobar que Vercel actualiza producción automáticamente.

---

## Fundamentos teóricos de la semana

### ¿Por qué trabajar en React en lugar de HTML, CSS y JS puro?

Cuando un proyecto crece más allá de un par de páginas estáticas, trabajar con HTML, CSS y JavaScript vanilla (`document.querySelector`, manipular el DOM a mano y duplicar bloques HTML en varios archivos) se vuelve difícil de mantener. **React** resuelve estos problemas mediante:

* **Arquitectura basada en componentes reutilizables:** en lugar de repetir la misma tarjeta, botón o barra de navegación en diez archivos HTML, creas un componente (como `<Tarjeta />`) y lo reutilizas con distintos datos.
* **UI declarativa y sincronizada con el estado:** en JS puro debes indicar paso a paso *cómo* buscar un nodo del DOM y cambiar su texto o clase cuando ocurre algo. En React describes *cómo debe verse* la interfaz según su estado y React actualiza solo las partes necesarias.
* **DOM Virtual y renderizado eficiente:** React mantiene una representación ligera en memoria del árbol de elementos y calcula el mínimo conjunto de cambios reales sobre el DOM del navegador, evitando repintados innecesarios.
* **Ecosistema y escalabilidad:** enrutamiento (`React Router`), manejo de estado, librerías de gráficos/animaciones, tipado con TypeScript y herramientas de compilación modernas con **Vite** (que ofrece *Hot Module Replacement* instantáneo al guardar cambios).

| Aspecto | HTML + CSS + JS puro | React + Vite |
| :--- | :--- | :--- |
| **Reutilización de interfaz** | Copiar/pegar bloques o cargar fragmentos manualmente | Componentes encapsulados y composables |
| **Actualización de la vista** | Manipulación manual del DOM (`textContent`, `classList`) | Actualización reactiva vinculada al estado y datos |
| **Organización a escala** | Suele volverse frágil al sumar vistas, filtros o datos dinámicos | Estructura modular por componentes y flujo de datos claro |
| **Curva de entrada** | Muy directa para páginas estáticas simples | Requiere entender JSX, componentes, bundlers y ciclo de build |

> **¿Cuándo basta con HTML, CSS y JS puro?** Para sitios informativos muy pequeños, landing pages estáticas sin estado complejo o ejercicios introductorios de maquetación básica. React brilla cuando la interfaz es interactiva, evoluciona en el tiempo o se compone de piezas repetibles.

---

### ¿Qué es el SEO y qué es el GEO?

Cuando publicamos una web (como nuestra entrega en Vercel), no basta con que funcione visualmente: necesitamos que las personas y los sistemas de búsqueda o respuesta puedan **descubrirla, entenderla y citarla**.

* **SEO (*Search Engine Optimization*):** conjunto de prácticas técnicas, de contenido y de autoridad orientadas a que los motores de búsqueda tradicionales (como Google) **rastreen, indexen y posicionen** una página web en los resultados orgánicos frente a consultas relevantes. Incluye títulos (`<title>`) y encabezados (`<h1>`–`<h6>`) claros, texto alternativo (`alt`) en imágenes, rendimiento y velocidad de carga, diseño adaptable a móviles y URLs limpias.
* **GEO (*Generative Engine Optimization*):** optimización de contenidos y estructuras web para que **motores de respuesta basados en IA generativa** (como Google AI Overviews, ChatGPT Search, Perplexity o asistentes LLM) comprendan con precisión el contexto, extraigan respuestas fiables y **referencien o recomienden** la fuente en sus respuestas generadas.

#### ¿Cómo aplicarlo desde esta Clase 01 en React?

1. **Semántica y claridad:** usar etiquetas con sentido (`<main>`, `<h1>`, párrafos descriptivos) y atributos `alt` reales en las imágenes ayuda tanto a usuarios y lectores de pantalla como a buscadores y modelos de IA.
2. **Metadatos en `index.html`:** el `<title>` y las etiquetas `<meta>` describen de qué trata la aplicación antes de que se ejecute toda la lógica.
3. **Nota técnica sobre SPAs en React:** una aplicación React estándar renderizada en el cliente (*Client-Side Rendering* / SPA) entrega inicialmente un `index.html` casi vacío que JavaScript completa al cargarse. Para proyectos de producción orientados a SEO/GEO exigente se suelen emplear estrategias como *Server-Side Rendering (SSR)*, *Static Site Generation (SSG)* o frameworks como Next.js/Astro.

---

## Guía paso a paso

### Paso 1: Verificar herramientas instaladas

Abre tu terminal (Git Bash en Windows, o Terminal en Linux/macOS) y verifica que tengas Node y Git listos:

```bash
node -v    # Debe mostrar v20.19 o superior (o v22.12+)
npm -v     # Debe mostrar v10.x o superior
git --version
```

> Las versiones recientes de Vite exigen Node 20.19+ o 22.12+. Si tu versión es anterior, actualiza Node desde [nodejs.org](https://nodejs.org/) antes de continuar.

> **Si es tu primera vez usando Git en este computador**, configura tu identidad antes de empezar:
> ```bash
> git config --global user.name "Tu Nombre"
> git config --global user.email "tu-correo-de-github@ejemplo.com"
> ```

---

### Paso 2: Crear el proyecto con Vite

Ubícate en la carpeta donde organizas tus materias y ejecuta el asistente de Vite:

```bash
npm create vite@latest clase01-react -- --template react
cd clase01-react
npm install
npm run dev
```

* `npm install`: descarga React, ReactDOM y Vite dentro de la carpeta `node_modules`.
* `npm run dev`: levanta el servidor local de desarrollo. Haz `Ctrl + Clic` sobre `http://localhost:5173` para abrirlo en el navegador.

> Según la versión del asistente, puede hacerte preguntas adicionales en terminal (por ejemplo, si deseas instalar y arrancar de inmediato). Si aparece alguna, elige la opción por defecto y continúa con los comandos de arriba.

---

### Paso 3: Anatomía de carpetas

```text
clase01-react/
├── node_modules/       # Librerías instaladas (NUNCA se sube a GitHub)
├── public/             # Archivos estáticos directos (favicon, robots.txt)
│   └── favicon.png     # Aquí pondremos nuestro nuevo ícono
├── src/                # Código fuente de nuestra aplicación React
│   ├── assets/         # Imágenes, íconos y fuentes que importaremos en JS
│   ├── App.css         # Estilos específicos del componente App
│   ├── App.jsx         # Componente principal (nuestra pantalla inicial)
│   ├── index.css       # Estilos globales (reset, colores de fondo, fuentes)
│   └── main.jsx        # Puente que inyecta <App/> dentro de index.html
├── .gitignore          # Lista de archivos/carpetas que Git debe ignorar
├── index.html          # Plantilla HTML única donde vive <div id="root">
└── package.json        # Manifiesto del proyecto, dependencias y scripts
```

---

### Paso 4: Cambiar el ícono (favicon) y el título (`index.html`)

1. Prepara un ícono cuadrado en formato `.png`, `.svg` o `.ico` (puedes usar [Lucide Icons](https://lucide.dev/), [Flaticon](https://www.flaticon.com/) o [Favicon.io](https://favicon.io/)).
2. Guarda ese archivo dentro de `public/` (por ejemplo: `public/favicon.png`).
3. Abre `index.html` y actualiza el `<head>`:

```html
<!doctype html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/png" href="/favicon.png" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mi Temática | Clase 01 React</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

> **Tip:** si el navegador sigue mostrando el ícono anterior de Vite por caché, recarga con `Ctrl + Shift + R` (o `Cmd + Shift + R` en Mac).

---

### Paso 5: Agregar texto e imagen en JSX (`src/App.jsx` y `src/App.css`)

1. Guarda la imagen de tu temática dentro de `src/assets/` (por ejemplo: `src/assets/portada.jpg`). *Evita espacios o tildes en el nombre del archivo.*
2. Reemplaza el contenido de `src/App.jsx` con esta plantilla base y adáptala a tu temática:

```jsx
import './App.css'
import portada from './assets/portada.jpg'

function App() {
  return (
    <main className="card">
      <span className="badge">Clase 01 - React + Vite</span>
      <h1>Nombre de tu Proyecto o Temática</h1>
      <p className="subtitle">Categoría, lema o frase corta representativa</p>

      <img
        src={portada}
        alt="Descripción clara de la imagen seleccionada para el proyecto"
        className="card-image"
      />

      <p className="description">
        Escribe aquí la descripción principal de tu temática. Asegúrate de que el texto
        sea claro, relevante y aporte contexto real sobre lo que estás presentando.
      </p>
    </main>
  )
}

export default App
```

3. **Vacía por completo** `src/index.css` (borra todo su contenido, deja el archivo en blanco) y reemplaza `src/App.css` con los siguientes estilos:

```css
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: system-ui, -apple-system, sans-serif;
  background-color: #0f172a;
  color: #f8fafc;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 1.5rem;
}

.card {
  background-color: #1e293b;
  border: 1px solid #334155;
  max-width: 520px;
  width: 100%;
  padding: 2rem;
  border-radius: 16px;
  text-align: center;
  box-shadow: 0 20px 35px rgba(0, 0, 0, 0.35);
}

.badge {
  display: inline-block;
  background-color: #38bdf8;
  color: #0f172a;
  font-size: 0.75rem;
  font-weight: 700;
  padding: 0.3rem 0.8rem;
  border-radius: 999px;
  margin-bottom: 1rem;
}

h1 {
  font-size: 1.75rem;
  margin-bottom: 0.35rem;
}

.subtitle {
  color: #94a3b8;
  font-size: 0.95rem;
  margin-bottom: 1.5rem;
}

.card-image {
  width: 100%;
  max-height: 300px;
  object-fit: cover;
  border-radius: 12px;
  margin-bottom: 1.5rem;
}

.description {
  color: #cbd5e1;
  font-size: 0.95rem;
  line-height: 1.6;
}
```

---

### Paso 6: Control de versiones en GitHub

Detén el servidor (`Ctrl + C`) o abre una segunda terminal en la carpeta del proyecto:

1. Crea un **repositorio nuevo y vacío** en [github.com/new](https://github.com/new) (sin marcar *Add a README* ni *Add .gitignore*).
2. Ejecuta los siguientes comandos:

```bash
# 1. Inicializar Git en la carpeta
git init

# 2. Verificar qué archivos se van a subir (node_modules NO debe aparecer)
git status

# 3. Primer commit con la base del proyecto
git add index.html package.json package-lock.json vite.config.js .gitignore
git commit -m "chore: inicializar proyecto base con Vite y React"

# 4. Segundo commit con tu personalización (texto, imagen y favicon)
git add .
git commit -m "feat: agregar texto, imagen y favicon de la tematica"

# 5. Conectar con tu repositorio remoto y subir
git branch -M main
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DE_TU_REPO.git
git push -u origin main
```

---

### Paso 7: Despliegue continuo en Vercel

1. Ingresa a [vercel.com](https://vercel.com/) y selecciona **Continue with GitHub**.
2. Haz clic en **Add New... > Project**, busca tu repositorio y presiona **Import**.
3. Verifica que en *Framework Preset* diga **Vite** y haz clic en **Deploy**.
4. Copia la URL pública generada (`https://tu-proyecto.vercel.app`) y valida que carguen tanto la imagen como el favicon.

> **Prueba de CI/CD:** cada vez que hagas un cambio local y ejecutes `git add .`, `git commit -m "..."` y `git push`, Vercel actualizará tu web automáticamente en segundos.

---

## Ejemplo y otras alternativas

### Ejemplo de referencia (temática: cartelera de cine independiente)

* **Título (`<h1>`):** *Festival de Cine de Montaña - Edición 2026*
* **Subtítulo:** *Muestra oficial de documentales y cortometrajes latinoamericanos*
* **Imagen (`src/assets/portada.jpg`):** afiche promocional o fotograma principal de la película destacada.
* **Favicon (`public/favicon.png`):** ícono minimalista de una claqueta de cine o cámara.
* **Descripción:** sinopsis corta de la función inaugural, fecha y sala de proyección.

### Otras alternativas técnicas

1. **Cargar imágenes desde `public/` vs `src/assets/`:**
   * **Con `import` desde `src/assets/` (recomendado):** Vite optimiza la imagen, le asigna un hash único en producción para evitar problemas de caché y te avisa en compilación si escribiste mal la ruta.
   * **Desde `public/` sin `import`:** si guardas la imagen en `public/images/foto.jpg`, puedes llamarla directamente como `<img src="/images/foto.jpg" alt="..." />`.
   * **URL externa:** puedes usar una imagen alojada en internet (`src="https://..."`), útil para prototipos rápidos.
2. **Alternativas para estilos:**
   * **CSS tradicional (`App.css`):** ideal para comenzar y comprender la vinculación directa de estilos.
   * **CSS Modules (`App.module.css`):** permite importar clases como objetos (`import styles from './App.module.css'`) evitando colisiones de nombres cuando el proyecto crece.
3. **Alternativas de despliegue:**
   * El mismo flujo conectado a GitHub funciona de manera equivalente en **Netlify** o **Cloudflare Pages** (comando de build: `npm run build`, carpeta de salida: `dist`).

---

## Checklist de verificación y solución rápida de errores

### Checklist antes de entregar

- [ ] Proyecto corriendo localmente sin errores en consola (`npm run dev`).
- [ ] Texto personalizado en `src/App.jsx` sin restos de la plantilla inicial de Vite.
- [ ] Imagen cargada correctamente con su atributo `alt` descriptivo.
- [ ] Favicon y `<title>` actualizados en `index.html`.
- [ ] Repositorio público en GitHub con al menos 2 commits desde terminal y sin `node_modules`.
- [ ] Enlace de Vercel activo (`*.vercel.app`) reflejando los últimos cambios.

### Errores frecuentes

* **`Failed to resolve import "./assets/portada.jpg"`:** revisa mayúsculas, minúsculas y la extensión exacta del archivo (`.jpg`, `.png`, `.webp`), ya que Linux/Vercel distinguen mayúsculas.
* **`Invalid DOM property 'class'. Did you mean 'className'?`:** en JSX se escribe `className` en lugar de `class`.
* **Imagen rota en Vercel pero visible en local:** evita rutas relativas como `../public/foto.jpg` o rutas locales del PC; usa siempre `import` desde `src/assets/` o `/archivo.ext` desde `public/`.