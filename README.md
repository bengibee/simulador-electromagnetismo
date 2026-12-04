# ElectroLab — Simulador de Cargas Eléctricas, Fuerzas y Campo Eléctrico

**Asignatura:** Mecánica y Electromagnetismo (Proyecto Final — Tercer Parcial)  
**Integrantes:** Villaurrutia Gil Raiza, Juarez Hernandez Aldo Alejandro  
**Grupo:** 2CM3
**
---

## Link: https://sites.google.com/view/simulado-de-cargas/full-page-embed

---

## 1. Descripción Breve

**ElectroLab Pastel** es una aplicación web interactiva diseñada para modelar sistemas de cargas eléctricas puntuales en una dimensión (**1D**, sobre el eje *x*) y en dos dimensiones (**2D**, sobre el plano cartesiano *xy*). El programa aplica la **Ley de Coulomb** (*k* = 8.99 × 10<sup>9</sup> N·m<sup>2</sup>/C<sup>2</sup>) y el **Principio de Superposición Vectorial** para calcular:

1. Las distancias individuales *r*<sub>i</sub>, el tipo de interacción (atractiva o repulsiva), las componentes cartesianas (*F*<sub>ix</sub>, *F*<sub>iy</sub>) y la magnitud de cada fuerza individual que actúa sobre una carga objetivo elegida por el usuario.
2. La fuerza neta resultante **F**<sub>neta</sub>, su magnitud, sus componentes y su dirección angular *θ* (o sentido en 1D).
3. El campo eléctrico total **E**<sub>total</sub> en al menos tres puntos de evaluación definidos por el usuario (*P*<sub>1</sub>, *P*<sub>2</sub>, *P*<sub>3</sub>, …), verificando además la relación vectorial **F**<sub>neta</sub> = *q*<sub>objetivo</sub> · **E**<sub>externo</sub>.
4. Representaciones gráficas interactivas: vectores de fuerza individual y neta, vectores de campo en puntos *P*<sub>k</sub>, trazado de líneas de campo mediante integración numérica de **Runge-Kutta de 4.º orden (RK4)**, malla vectorial y mapa de intensidad/temperatura logarítmico, con exportación directa a imagen **PNG**.

---

## 2. Lenguaje, Tecnologías y Librerías Utilizadas

El proyecto está construido con tecnologías web estándar de ejecución nativa en navegador, sin requerir instalación de dependencias externas ni servidores complejos:

- **HTML5 (`Canvas 2D API`):** Estructura semántica de la aplicación y renderizado gráfico en tiempo real de ejes cartesianos, cargas, vectores, líneas de campo y mapa de temperatura.
- **CSS3 (`Custom Properties`, `Grid` y `Flexbox`):** Diseño responsivo de alta legibilidad y tipografía matemática limpia.
- **JavaScript Vanilla (ES6+):** Motor físico de Ley de Coulomb, superposición vectorial, validaciones de entrada (datos numéricos, mínimo de cargas, prevención de colisiones y singularidades *r* = 0), integración RK4 para líneas de campo y manipulación interactiva mediante arrastre con ratón.
- **Google Fonts:** Tipografías *Fraunces* (encabezados), *Quicksand* (interfaz) y *JetBrains Mono* (coordenadas y salidas numéricas).

---

## 3. Instrucciones de Instalación y Ejecución

### Opción A: Ejecución local directa (sin instalación)
1. Descarga y descomprime la carpeta del proyecto (o clona el repositorio con `git clone <https://github.com/bengibee/simulador-electromagnetismo/tree/main>`).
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
   - *q*<sub>1</sub> = +5.0 μC en (0.0 m, 0.0 m)
   - *q*<sub>2</sub> = −4.0 μC en (3.0 m, 0.0 m)
   - *q*<sub>3</sub> = +2.0 μC en (0.0 m, 4.0 m)
3. Selecciona **`q3 (+2 μC)`** como **Carga objetivo** y define tres puntos de campo: *P*<sub>1</sub>(1.5, 2.0), *P*<sub>2</sub>(3.0, 4.0) y *P*<sub>3</sub>(−1.5, 1.5).
4. **Resultados obtenidos:**
   - Fuerza de *q*<sub>1</sub> → *q*<sub>3</sub> (*r* = 4.000 m, repulsiva): *F*<sub>1x</sub> = 0.0000 N, *F*<sub>1y</sub> = +5.619 × 10<sup>−3</sup> N.
   - Fuerza de *q*<sub>2</sub> → *q*<sub>3</sub> (*r* = 5.000 m, atractiva): *F*<sub>2x</sub> = +1.726 × 10<sup>−3</sup> N, *F*<sub>2y</sub> = −2.301 × 10<sup>−3</sup> N.
   - **Fuerza neta sobre *q*<sub>3</sub>:** |**F**<sub>neta</sub>| = 3.740 × 10<sup>−3</sup> N, *F*<sub>neta,x</sub> = +1.726 × 10<sup>−3</sup> N, *F*<sub>neta,y</sub> = +3.318 × 10<sup>−3</sup> N, dirección *θ* = 62.52°.
5. Presiona **`Exportar PNG`** en la esquina superior derecha del lienzo para descargar la captura gráfica del sistema.

---

## 5. Estructura del Repositorio

```text
Simulador_Cargas_Campo_Electrico/
├── index.html          # Código fuente completo (interfaz, estilos, motor físico y Canvas 2D)
├── README.md           # Documentación del proyecto, instalación y ejemplo de uso
└── casos_prueba.json   # Datos estructurados de los 3 casos de prueba del reporte
