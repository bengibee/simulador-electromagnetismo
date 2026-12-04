 # ElectroLab Pastel — Simulador de Cargas Eléctricas, Fuerzas y Campo Eléctrico

**Asignatura:** Mecánica y Electromagnetismo (Proyecto Final — Tercer Parcial)  
**Integrantes:** Villaurrutia Gil Raiza, Juarez Hernandez Aldo Alejandro  
**Grupo:** 2CM3

---

## 1. Descripción Breve

**ElectroLab Pastel** es una aplicación web interactiva diseñada para modelar sistemas de cargas eléctricas puntuales en una dimensión (**1D**, sobre el eje $x$) y en dos dimensiones (**2D**, sobre el plano cartesiano $xy$). El programa aplica la **Ley de Coulomb** ($k = 8.99 \times 10^9\text{ N}\cdot\text{m}^2/\text{C}^2$) y el **Principio de Superposición Vectorial** para calcular:

1. Las distancias individuales $r_i$, el tipo de interacción (atractiva o repulsiva), las componentes cartesianas $(F_{ix}, F_{iy})$ y la magnitud de cada fuerza individual que actúa sobre una carga objetivo elegida por el usuario.
2. La fuerza neta resultante $\vec{F}_{\text{neta}}$, su magnitud, sus componentes y su dirección angular $\theta$ (o sentido en 1D).
3. El campo eléctrico total $\vec{E}_{\text{total}}$ en al menos tres puntos de evaluación definidos por el usuario ($P_1, P_2, P_3, \dots$), verificando además la relación vectorial $\vec{F}_{\text{neta}} = q_{\text{objetivo}}\vec{E}_{\text{externo}}$.
4. Representaciones gráficas interactivas: vectores de fuerza individual y neta, vectores de campo en puntos $P_k$, trazado de líneas de campo mediante integración numérica de **Runge-Kutta de 4.º orden (RK4)**, malla vectorial y mapa de intensidad/temperatura logarítmico, con exportación directa a imagen **PNG**.

---

## 2. Lenguaje, Tecnologías y Librerías Utilizadas

El proyecto está construido con tecnologías web estándar de ejecución nativa en navegador, sin requerir instalación de dependencias externas ni servidores complejos:

- **HTML5 (`Canvas 2D API`):** Estructura semántica de la aplicación y renderizado gráfico en tiempo real de ejes cartesianos, cargas, vectores, líneas de campo y mapa de temperatura.
- **CSS3 (`Custom Properties`, `Grid` y `Flexbox`):** Diseño responsivo de alta legibilidad y tipografía matemática limpia.
- **JavaScript Vanilla (ES6+):** Motor físico de Ley de Coulomb, superposición vectorial, validaciones de entrada (datos numéricos, mínimo de cargas, prevención de colisiones y singularidades $r = 0$), integración RK4 para líneas de campo y manipulación interactiva mediante arrastre con ratón.
- **Google Fonts:** Tipografías *Fraunces* (encabezados), *Quicksand* (interfaz) y *JetBrains Mono* (coordenadas y salidas numéricas).

---

## 3. Instrucciones de Instalación y Ejecución

### Opción A: Ejecución local directa (sin instalación)
1. Descarga y descomprime la carpeta del proyecto (o clona el repositorio con `git clone <URL_DEL_REPOSITORIO>`).
2. Ubica el archivo principal **`index.html`**.
3. Haz doble clic sobre **`index.html`** para abrirlo en cualquier navegador moderno (Google Chrome, Microsoft Edge, Firefox o Safari).

### Opción B: Ejecución mediante servidor local (opcional)
Si deseas ejecutarlo desde un entorno de desarrollo como Visual Studio Code:
1. Abre la carpeta del proyecto en VS Code.
2. Inicia la extensión **Live Server** sobre `index.html` (o ejecuta `python -m http.server 8000` en la terminal dentro de la carpeta del proyecto y abre `http://localhost:8000`).

---

## 4. Ejemplo de Uso (Caso 2 en 2D)

1. En la barra superior del simulador, selecciona **Dimensión espacial: `2D (Plano cartesiano xy)`**, **Unidad de carga: `Microcoulombs (μC)`** y **Unidad de posición: `Metros (m)`** (o haz clic en el botón de acceso rápido **`Caso 2 (2D)`**).
2. Ingresa tres cargas puntuales:
   - $q_1 = +5.0\ \mu\text{C}$ en $(0.0\text{ m},\ 0.0\text{ m})$
   - $q_2 = -4.0\ \mu\text{C}$ en $(3.0\text{ m},\ 0.0\text{ m})$
   - $q_3 = +2.0\ \mu\text{C}$ en $(0.0\text{ m},\ 4.0\text{ m})$
3. Selecciona **`q3 (+2 μC)`** como **Carga objetivo** y define tres puntos de campo: $P_1(1.5, 2.0)$, $P_2(3.0, 4.0)$ y $P_3(-1.5, 1.5)$.
4. **Resultados obtenidos:**
   - Fuerza de $q_1 \to q_3$ ($r = 4.000\text{ m}$, repulsiva): $F_{1x} = 0.0000\text{ N}$, $F_{1y} = +5.619\times 10^{-3}\text{ N}$.
   - Fuerza de $q_2 \to q_3$ ($r = 5.000\text{ m}$, atractiva): $F_{2x} = +1.726\times 10^{-3}\text{ N}$, $F_{2y} = -2.301\times 10^{-3}\text{ N}$.
   - **Fuerza neta sobre $q_3$:** $|\vec{F}_{\text{neta}}| = 3.740\times 10^{-3}\text{ N}$, $F_{\text{neta},x} = +1.726\times 10^{-3}\text{ N}$, $F_{\text{neta},y} = +3.318\times 10^{-3}\text{ N}$, dirección $\theta = 62.52^\circ$.
5. Presiona **`Exportar PNG`** en la esquina superior derecha del lienzo para descargar la captura gráfica del sistema.

---

## 5. Estructura del Repositorio

```text
Simulador_Cargas_Campo_Electrico/
├── index.html          # Código fuente completo (interfaz, estilos, motor físico y Canvas 2D)
├── README.md           # Documentación del proyecto, instalación y ejemplo de uso
└── casos_prueba.json   # Datos estructurados de los 3 casos de prueba del reporte
```
