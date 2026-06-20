# MenteLibre – Portal de Acceso y Comparativa de Agentes

- **Autor:** Valeria Mansueto Galeano
- **Materia:** Desarrollo de Sistemas Web (Front End) - IFTS N.°29
- **Despliegue Unificado (Vercel):** <a href="https://pfo-2-escritura-creativa-bso3.vercel.app/" target="_blank" rel="noopener noreferrer">Link al despliegue</a>

---

## 📝 Prompt Utilizado

```text
You are an elite Frontend Engineer and Senior UI/UX Designer. Your task is to generate a fully functional, production-ready, single-file Landing Page for an exclusive Creative Writing Workshop. The main feature is an interactive, ultra-minimalist client-side "Biometric Personal Diary".

<system_constraints>
- Provide the entire solution in a SINGLE, SELF-CONTAINED `index.html` file.
- Include all CSS inside a `<style>` tag using Tailwind CSS via CDN, and all JavaScript inside a `<script>` tag.
- CRITICAL: Do NOT use any placeholders, shortcuts, or `// TODO` comments. Every feature, library initialization, loop, and visual transition must be 100% written, functional, and complete.
- LANGUAGE RULE: Every word visible to the user on the website UI (buttons, headings, texts, forms, placeholders, alerts) MUST be entirely in Spanish, even though these instructions are in English.
- The project will be deployed directly to Vercel and must run entirely on the client-side.
</system_constraints>

<context>
The website promotes a premium Creative Writing Workshop. To guarantee absolute privacy, the site features an experimental digital diary that displays text ONLY when the registered owner's face is actively present in front of the webcam.
</context>

<ui_design_system>
- Style: Ultra-minimalist, literary, clean, resembling high-quality book paper.
- Palette: Warm off-white/bone background (`#fdfbf7` or `#f4f1ea`), pure dark charcoal/black text (`#1e1e1e`), and elegant, subtle borders. Strictly NO heavy dark cards, glowing gradients, or cyberpunk elements.
- Layout: The interactive writing space must feel like writing directly "on the same continuous sheet of paper" where the pencil-drawn face background resides. No separate floating modal containers or boxed viewports over the face.
</ui_design_system>

<biometric_privacy_logic>
- External Libraries: Load `face-api.js` via official CDN: https://cdn.jsdelivr.net/npm/face-api.js@0.22.2/dist/face-api.min.js
- Owner Registration: On the very first successful face scan, extract the facial descriptor vector and save it securely in `localStorage` as the "Owner".
- Active Continuous Lock (Crucial): Implement a continuous detection loop.
  1. If NO face is detected (e.g., camera covered), immediately hide or heavily blur the text area content with a clean message saying "Diario Bloqueado - Rostro no detectado".
  2. If a face IS detected, compare its descriptor vector against the stored Owner profile. If the distance exceeds the threshold (meaning it is a different person's face), immediately hide/blur the text to protect privacy.
  3. Reveal the text seamlessly ONLY when the genuine Owner's face matches and is actively looking at the screen.
</biometric_privacy_logic>

<mandatory_sections>
1. HEADER: Minimalist top navigation bar with clean text links in Spanish (#inicio, #taller, #privacidad, #testimonios, #contacto).
2. HERO SECTION (#inicio): Minimalist layout featuring an evocative literary title in Spanish (e.g., "Tu mente, tus reglas. Un espacio de escritura blindado por tu mirada") and a clean, elegant CTA button to activate the system.
3. ABOUT THE WORKSHOP (#taller): A beautiful, editorial-style description of the Creative Writing Workshop and how this tool helps authors write without inhibitions.
4. PRIVACY WARNING (#privacidad): A clear section explaining that facial recognition runs 100% locally in the browser. Explicitly warn the user in Spanish that the content will instantly disappear if they block the webcam or if someone else looks at the screen.
5. INTERACTIVE SECTION:
   - Paper Canvas Background: A hidden video feed that continuously processes frames into a visible `<canvas>`. This canvas must apply a real-time charcoal/pencil-sketch filter (detecting edges/lines) of the user's face, rendered with very low opacity directly onto the main bone-colored background sheet.
   - The Diary Canvas: A completely transparent, full-width elegant textarea sitting directly *on top* of the pencil-sketch background. Writing should look like it's being inked directly onto the paper with your sketched face underneath.
   - Expression-Based Prompts: Use face-api's emotion or landmark analysis. When the user requests inspiration, dynamically read their facial expression/state and display an inspiring trigger sentence in Spanish tailored to that mood (e.g., if looking serious/sad: dynamic dramatic prompts; if neutral: mysterious prompts) to beat writer's block.
   - Persistence: A discrete "Guardar Entrada" button that commits text to `localStorage`. Automatically reload it when the owner unlocks the section.
   - Camera Fallback: An elegant fallback password input ("admin123") in Spanish for environments without a camera.
6. TESTIMONIALS (#testimonios): 3 static, realistic reviews in Spanish from former students describing how the workshop and the biometric sheet unlocked their creativity.
7. REGISTRATION FORM (#contacto): A permanently visible, beautiful minimalist form dedicated exclusively to "Inscripción a los Talleres de Escritura".
8. FOOTER: Clean typography with social links and copyright notices in Spanish.
</mandatory_sections>

Please output the complete, raw, un-truncated HTML code now.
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
