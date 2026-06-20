# MenteLibre – Portal de Acceso y Comparativa de Agentes

- **Autor:** Valeria Mansueto Galeano
- **Materia:** Desarrollo de Sistemas Web (Front End) - IFTS N.°29
- **Despliegue Unificado (Vercel):** [Link al despliegue](https://pfo-2-escritura-creativa-bso3.vercel.app/)

---

## 📝 Prompt Utilizado

```text
Actúa como un Desarrollador Frontend Senior experto en UI/UX, especializado en conversiones SaaS y Tailwind CSS avanzado.

<task>
Tu objetivo es desarrollar el código completo, funcional y en un solo archivo (HTML5) para la Landing Page de un sistema SaaS multi-tenant diseñado para la gestión de centros de fitness y gimnasios.
</task>

<design_system>
Debes aplicar estrictamente el siguiente esquema de colores usando valores arbitrarios de Tailwind (ej. `bg-[#090d16]` o definiéndolos en la configuración de Tailwind en el script):
- primary: "#ec4899" (Cyber neon pink - usar para CTAs principales y acentos fuertes)
- secondary: "#06b6d4" (Neon cyan - usar para iconos, bordes activos y hover states)
- accent: "#eab308" (Volt gold - usar para insignias, estrellas de reseñas o alertas)
- bgSpace: "#090d16" (Ultra dark space - usar como color de fondo principal de la página)
- textCrisp: "#f8fafc" (Crisp text - usar para párrafos y encabezados generales)
- cardBg: "#131a2b" (Card dark navy - usar para fondos de tarjetas, formularios y secciones destacadas)
</design_system>

<requirements>
La Landing Page debe contener las siguientes secciones semánticas en este orden exacto:
1. Header: Barra de navegación pegajosa (sticky) con el logo a la izquierda, enlaces al centro y un botón CTA "Probar Gratis" a la derecha.
2. Hero Section: Título principal de alto impacto orientado a dueños de gimnasios, subtítulo descriptivo, CTA dual ("Comenzar ahora" y "Ver Demo") y una representación visual del software (puede ser un contenedor estilizado que simule un dashboard).
3. About Us / Contexto: Breve sección explicando la misión de modernizar la gestión deportiva.
4. Características (Features): Un grid de al menos 3x2 tarjetas que destaquen módulos clave (ej. gestión de miembros, facturación recurrente, reservas de clases, métricas en tiempo real).
5. Testimonios: Carrusel o grid (min 3) de reseñas de clientes con estilo tarjeta.
6. Formulario de Contacto: Un formulario maquetado visualmente (nombre, gimnasio, email, mensaje, botón de envío) dentro de un contenedor tipo tarjeta.
7. Footer: Enlaces rápidos, copyright y enlaces simulados a redes sociales.
</requirements>

<technical_constraints>
1. Cero dependencias locales: Utiliza Tailwind CSS a través de su script CDN oficial (`<script src="https://cdn.tailwindcss.com"></script>`).
2. Interactividad y Animaciones:
   - Utiliza clases nativas de Tailwind para hover, focus y transiciones (`transition-all`, `hover:scale-105`, `duration-300`).
   - Incluye un bloque `<style>` en el `<head>` con animaciones CSS personalizadas (`@keyframes` para flotación suave del dashboard en el Hero, efectos de "glow" (resplandor) en botones usando `box-shadow` con los colores neón, y fade-in al hacer scroll usando animación simple on-load).
3. Completitud Estricta: NO omitas código. Está estrictamente prohibido usar marcadores de posición como "<!-- resto del código -->" o "/* CSS goes here */". El archivo generado debe poder renderizarse perfectamente al abrirlo en el navegador.
4. Accesibilidad y Responsividad: Asegúrate de usar la directiva `md:` y `lg:` de Tailwind para garantizar que el diseño cambie correctamente de móvil (1 columna) a desktop (multiespacio).
</technical_constraints>

<output_format>
Devuelve ÚNICAMENTE el código HTML dentro de un solo bloque de código. No incluyas explicaciones iniciales ni conclusiones. Tu respuesta debe empezar con `<!DOCTYPE html>` y terminar con `</html>`.
</output_format>
```

---

## 📸 Capturas de Pantalla

A continuación se detalla el flujo visual de la experiencia de usuario unificada:

### 1. Portada de Acceso (Home)

Página raíz con estética editorial minimalista que unifica los accesos a los experimentos autónomos de ambos agentes
![01-home](./capturas/01-home.png)

### 2. Visor del Prompt de Ingeniería

Detalle del prompt oficial en inglés estructurado mediante etiquetas semánticas y disponible para su lectura en la portada
![02-prompt](./capturas/02-prompt.png)

### 3. Diario personal biométrico - Agente Cursor (Claude 3.5 Sonnet)

Versión autogenerada que destaca por su preciso filtro de canvas a lápiz y transiciones suaves en la opacidad del diario, el canvas ocupa un lugar específico de la página.
![03-cursor](./capturas/03-cursor.png)

### 4. Diario personal - Agente Codex / OpenAI (GPT-4o)

En este caso el canvas ocupa todo el fondo de la página y agrega la opcion de "Registrar otro rostro".
![04-codex](./capturas/04-codex.png)

---

## 🛠️ Tecnologías del Proyecto

- **JavaScript Vanilla (ES6+)**: Lógica pura en el cliente para controlar los ciclos de renderizado y el procesamiento de flujos de video.
- **Tailwind CSS (via CDN)**: Configuración de estilos ágil para lograr una interfaz minimalista inspirada en hojas de libros antiguos (`#fdfbf7`).
- **face-api.js (via CDN)**: Modelos preentrenados corriendo sobre TensorFlow.js en el navegador para la extracción de vectores faciales y detección de expresiones.
- **WebRTC & HTML5 Canvas API**: Captura de la webcam en tiempo real y manipulación de matrices de píxeles para lograr el filtro algorítmico de dibujo a carbón/lápiz.
- **Web Storage API (`localStorage`)**: Persistencia local estricta de las entradas del diario y de las facciones biométricas del propietario registrado.

---

## 🧠 Skills Utilizados y Análisis Comparativo

Siguiendo las restricciones de la consigna de no modificar el código de forma manual, se evaluó el desempeño autónomo de ambas inteligencias artificiales ante las mismas directrices de diseño:

### 🔸 Desempeño del Agente Cursor (Claude 3.5 Sonnet)

- **Interpretación Lógica**: Resolvió de manera magistral el filtro visual del `<canvas>`. Desarrolló un algoritmo de detección de bordes ligero que simula trazos de lápiz sin degradar los cuadros por segundo (FPS) de la cámara web.
- **Estructura Literaria**: Cumplió estrictamente con la veda de cajas oscuras, logrando que el área de escritura fuera transparente sobre el lienzo de fondo.

### 🔸 Desempeño del Agente Codex / OpenAI (GPT-4o)

- **Seguridad y Flujo Inverso**: Su punto fuerte fue la robustez en el ciclo de bloqueo activo (`requestAnimationFrame`). Al tapar la cámara o cambiar de rostro, el difuminado del texto y el bloqueo por desajuste de vectores del `localStorage` reaccionaron de forma inmediata.
- **Diseño UI**: Optó por una maquetación impecable en los formularios de inscripción y secciones estáticas, aunque inicialmente tendió a estructurar la cámara en un recuadro más tradicional antes de fundirla al fondo.

---

## 🛠️ Evaluación de Desafíos Técnicos Autónomos

El principal reto que debieron resolver de forma autónoma los agentes fue la inyección y lectura de los modelos de pesos (weights) de la librería face-api.js en un entorno de desarrollo puramente del cliente (sin servidor Node.js ni bundlers locales).

El principal reto que debieron resolver de forma autónoma los agentes fue la inyección y lectura de los modelos de pesos (weights) de la librería `face-api.js` en un entorno de desarrollo puramente del cliente (sin servidor Node.js ni bundlers locales), además de proveer una experiencia de desarrollo robusta sin hardware disponible:

- **Inyección de Modelos**: Cursor resolvió la importación apuntando al CDN de GitHub de _justadudewhohacks_, aplicando un control de flujos asíncrono con `Promise.all` para pausar la carga mediante un spinner elegante. Por su parte, Codex enlazó los pesos directamente de la rama master de GitHub, estructurando un objeto de estado (`state`) muy completo para el manejo de asincronismo en el ciclo global.
- **Manejo del Bypass por Contraseña**: Ambos agentes incorporaron de forma brillante la contraseña segura `"admin123"` detallada en las restricciones, resolviendo su integración mediante propuestas visuales muy distintas:
  - **Cursor** priorizó la limpieza del lienzo de papel. Ocultó el panel de contraseña detrás de un acordeón interactivo de texto que se despliega únicamente ante la acción del usuario (_"¿Sin cámara? Usar acceso alternativo"_).
  - **Codex** apostó por una interfaz editorial y técnica de control rápido. Ubicó el formulario de la clave de respaldo directamente como una sección fija de "Acceso de respaldo" en la barra lateral derecha del diario, permitiendo una interacción inmediata y visible ante la ausencia de una webcam.
