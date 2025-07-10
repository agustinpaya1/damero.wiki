<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Camera Calibration Viewer</h1>
<p>Un visor personalizado para la calibración de cámaras con rejilla superpuesta que facilita la captura sistemática de imágenes para el cálculo de parámetros intrínsecos.</p>
<h2>Características</h2>
<ul>
<li><strong>Compatibilidad dual</strong>: Soporta cámaras Basler (vía PyPylon) y webcams estándar</li>
<li><strong>Rejilla de guía</strong>: Overlay visual que divide la imagen en regiones para garantizar cobertura completa</li>
<li><strong>Detección automática</strong>: Reconoce automáticamente patrones de damero 10x7</li>
<li><strong>Seguimiento de progreso</strong>: Monitoriza cuántas imágenes se han capturado en cada región</li>
<li><strong>Guardado automático</strong>: Almacena las imágenes con metadata de posición y timestamp</li>
</ul>
<h2>Requisitos</h2>
<h3>Dependencias Python</h3>
<pre><code class="language-bash">pip install opencv-python numpy pypylon
</code></pre>
<h3>Hardware</h3>
<ul>
<li>Cámara Basler compatible con PyPylon (opcional)</li>
<li>Webcam USB (alternativa)</li>
<li>Damero de calibración 10x7 cuadrados</li>
</ul>
<h2>Instalación</h2>
<ol>
<li>Clona el repositorio:</li>
</ol>
<pre><code class="language-bash">git clone &lt;repository-url&gt;
cd camera-calibration-viewer
</code></pre>
<ol start="2">
<li>Instala las dependencias:</li>
</ol>
<pre><code class="language-bash">pip install -r requirements.txt
</code></pre>
<ol start="3">
<li>Ejecuta el programa:</li>
</ol>
<pre><code class="language-bash">python CalibrationViewer.py
</code></pre>
<h2>Uso</h2>
<h3>Controles</h3>

Tecla | Función
-- | --
ESPACIO | Capturar imagen (solo si se detecta el damero)
R | Reiniciar contadores de región
Q / ESC | Salir del programa


<h3>Proceso de calibración</h3>
<ol>
<li><strong>Inicio</strong>: El programa detecta automáticamente la cámara disponible</li>
<li><strong>Posicionamiento</strong>: Coloca el damero en diferentes posiciones siguiendo la rejilla superpuesta</li>
<li><strong>Captura</strong>: Presiona <code>ESPACIO</code> cuando el damero esté bien posicionado</li>
<li><strong>Cobertura</strong>: Asegúrate de cubrir todas las regiones (indicadas por colores)</li>
<li><strong>Finalización</strong>: Las imágenes se guardan automáticamente en <code>calibration_images/</code></li>
</ol>
<h3>Indicadores visuales</h3>
<ul>
<li><strong>Círculos rojos</strong>: Regiones sin capturas (0 imágenes)</li>
<li><strong>Círculos amarillos</strong>: Regiones con cobertura mínima (1 imagen)</li>
<li><strong>Círculos verdes</strong>: Regiones bien cubiertas (2+ imágenes)</li>
</ul>
<h2>Configuración</h2>
<h3>Parámetros modificables</h3>
<p>En el archivo <code>CalibrationViewer.py</code>, puedes ajustar:</p>
<pre><code class="language-python"># Configuración de la rejilla
viewer = CalibrationViewer(
    grid_rows=3,           # Filas de la rejilla
    grid_cols=4,           # Columnas de la rejilla
    save_folder="calibration_images"  # Carpeta de destino
)
</code></pre>
<h3>Configuración de cámara</h3>
<p>Para cámaras Basler, el programa configura automáticamente:</p>
<ul>
<li>Resolución máxima disponible</li>
<li>Captura continua con estrategia de última imagen</li>
<li>Formato de salida BGR8</li>
</ul>
<h2>Estructura de archivos</h2>
<pre><code>project/
├── CalibrationViewer.py     # Programa principal
├── calibration_images/      # Imágenes capturadas
│   ├── calib_001_r0c1_20241210_143052.png
│   ├── calib_002_r1c2_20241210_143108.png
│   └── ...
├── requirements.txt         # Dependencias
└── README.md               # Esta documentación
</code></pre>
<h3>Nomenclatura de archivos</h3>
<p>Las imágenes se guardan con el formato:</p>
<pre><code>calib_{número:03d}_r{fila}c{columna}_{timestamp}.png
</code></pre>
<p>Ejemplo: <code>calib_001_r0c1_20241210_143052.png</code></p>
<ul>
<li><code>001</code>: Número de captura</li>
<li><code>r0c1</code>: Región 0,1 (fila 0, columna 1)</li>
<li><code>20241210_143052</code>: Fecha y hora de captura</li>
</ul>
<h2>Resolución de problemas</h2>
<h3>Error: "PyPylon no disponible"</h3>
<p><strong>Solución</strong>: El programa usará automáticamente la webcam como alternativa. Para usar cámaras Basler, instala PyPylon:</p>
<pre><code class="language-bash">pip install pypylon
</code></pre>
<h3>Error: "No se pudo abrir ninguna cámara"</h3>
<p><strong>Causas posibles</strong>:</p>
<ul>
<li>Cámara en uso por otra aplicación</li>
<li>Drivers no instalados</li>
<li>Permisos insuficientes</li>
</ul>
<p><strong>Solución</strong>: Cierra otras aplicaciones que usen la cámara y verifica los drivers.</p>
<h3>No se detecta el damero</h3>
<p><strong>Verificaciones</strong>:</p>
<ul>
<li>El damero debe tener exactamente 10x7 cuadrados internos</li>
<li>Buena iluminación uniforme</li>
<li>Damero completamente visible en la imagen</li>
<li>Contraste adecuado entre cuadrados blancos y negros</li>
</ul>
<h3>Baja calidad de calibración</h3>
<p><strong>Recomendaciones</strong>:</p>
<ul>
<li>Captura al menos 2-3 imágenes por región</li>
<li>Varía la orientación del damero (0°, 45°, 90°)</li>
<li>Incluye diferentes distancias (cerca, media, lejos)</li>
<li>Asegúrate de cubrir especialmente las esquinas de la imagen</li>
</ul>
<h2>Algoritmo de detección</h2>
<p>El programa utiliza <code>cv2.findChessboardCorners()</code> para detectar el patrón de damero y calcula:</p>
<ol>
<li>Centro geométrico del patrón detectado</li>
<li>Región de la rejilla correspondiente</li>
<li>Actualización de contadores de cobertura</li>
</ol>
<h2>Contribuciones</h2>
<p>Para contribuir al proyecto:</p>
<ol>
<li>Fork el repositorio</li>
<li>Crea una rama para tu feature (<code>git checkout -b feature/nueva-funcionalidad</code>)</li>
<li>Commit tus cambios (<code>git commit -am 'Agregar nueva funcionalidad'</code>)</li>
<li>Push a la rama (<code>git push origin feature/nueva-funcionalidad</code>)</li>
<li>Crea un Pull Request</li>
</ol>
<h2>Licencia</h2>
<p>Este proyecto está bajo la Licencia MIT. Ver archivo <code>LICENSE</code> para más detalles.</p>
<h2>Contacto</h2>
<p>Para reportar bugs o solicitar features, abre un issue en GitHub.</p>
<hr>
<p><strong>Nota</strong>: Este visor está optimizado para calibraciones de cámaras industriales y científicas donde se requiere precisión en la cobertura de la imagen.</p></body></html><!--EndFragment-->
</body>
</html>
