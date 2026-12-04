---
titulo: "Escaneo 3D de Bustos e Impresión de Alta Resolución"
autor: "Andrea Paola Carmona Casiano"
---

# Escaneo 3D de Bustos e Impresión de Alta Resolución

## 1. Adquisición y Escaneo 3D

### 1.1 Configuración Inicial y Protocolo de Captura
El punto de partida fue la digitalización tridimensional de los ocho integrantes del equipo utilizando el escáner proporcionado en clase y el software **RealityScan / Creality Scan**

1. **Inicialización del Proyecto:** Se conectó el escáner al equipo de cómputo y se generó un **Nuevo Proyecto** para cada integrante
2. **Control de Distancia Óptima:** Durante el recorrido alrededor del sujeto, se monitoreó constantemente el indicador visual de distancia en tiempo real para garantizar la captura de la nube de puntos sin pérdida de seguimiento (*tracking*):
   - **Azul:** Sensor demasiado cerca de la superficie
   - **Verde:** Distancia óptima de trabajo; captura continua y estable
   - **Amarillo / Rojo:** Sensor demasiado lejos; provoca pérdida de precisión y que el escáner se trabe

> **Nota de Aclaración:** En los momentos en que el escáner se alejaba demasiado y perdía el rastro, fue necesario regresar el sensor hacia una zona previamente capturada para que el sistema reubicara la geometría y permitiera continuar sobre el mismo escaneo sin duplicar capas

![Proceso de escaneo](./img_escaner/escaneo_proceso.jpeg){ width=35% } <br>

[*Proceso de escaneo 3D*](./img_escaner/escaneo_video.mp4) <br>

---

## 2. Procesamiento de Nube de Puntos y Malla

Una vez finalizada la captura en crudo (*Raw*) de los ocho bustos, se procesaron los archivos dentro del software de escaneo mediante dos etapas secuenciales para depurar el ruido ambiental y construir una superficie sólida

### 2.1 Etapa 1: Fusión (Point Cloud Fusion)
Para consolidar los cuadros capturados y reducir el peso computacional del modelo, se aplicaron los siguientes parámetros: <br>
- **Resolución:** **0.5 mm** (promedia los **13,175 marcos** capturados, conservando el detalle facial y reduciendo el peso del archivo) <br>
- **Eliminación de ruido:** **50%** (limpia los puntos sueltos de color naranja generados alrededor del cabello y el pecho) <br>
- Se ejecutó **Aplicar** para consolidar la nube de puntos fusionada

### 2.2 Etapa 2: Generación y Optimización de Malla (Meshing)
Posteriormente, la nube fusionada se convirtió en una malla poligonal configurando los siguientes valores: <br>
- **Triángulos:** **0.2M** (equilibrio entre definición de rasgos y fluidez de procesamiento) <br>
- **Suavizado de malla:** **Medio** (disimula la textura rugosa de la ropa sin borrar los rasgos del rostro) <br>
- **Suavizado de límites:** **Medio** <br>
- **Quitar piezas aisladas:** **5%** (elimina fragmentos flotantes residuales) <br>
- **Rellenar agujeros pequeños:** **ON** con perímetro configurado en **35** o **40** (cierra perforaciones en zonas de difícil acceso óptico) <br>
- **Totalmente cerrado:** **OFF** <br>

![Escaneo Crudo](./img_escaner/crudo.png){ width=35% }
![Modelo Fusionado](./img_escaner/fusion.png){ width=35% }
![Malla Final](./img_escaner/malla.png){ width=35% }

---

## 3. Acondicionamiento y Ensamblaje en Bambu Lab Studio

Debido a la alta densidad poligonal de las mallas resultantes (0.2M de triángulos), importar los escaneos en software CAD como SolidWorks provocaba tiempos de carga excesivos y bloqueos del programa. Para conservar la calidad original sin decimar la geometría, se exportaron directamente a **Bambu Lab Studio**

### 3.1 Combinación y Ajuste Dimensional
1. **Combinación de Cuerpos:** Se importaron tanto la base (pedestal) como el escaneo del busto y se utilizó la herramienta **Combinar** para agrupar ambos componentes y manipularlos en conjunto
2. **Posicionamiento y Escala:** Se ajustó la altura de la cabeza a **50** para centrarla adecuadamente y lograr una proporción equilibrada respecto a la base

### 3.2 Ensamblaje por Caras y Generación de Soportes
1. **Alineación Exacta (*Assemble*):** Mediante la herramienta **Ensamblar**, se seleccionó la cara superior de la base donde se montaría la figura y posteriormente la cara inferior del busto escaneado, logrando un acople directo y nivelado
2. **Soportes:** Se ajustó la posición final y se habilitaron soportes estructurales para sostener los voladizos pronunciados del rostro (mentón, nariz y orejas)

![Modelos antes del ensamble](./img_escaner/antes.png){ width=35% }
![Ensamblaje final](./img_escaner/armado.png){ width=35% }

---

## 4. Impresión 3D y Comparativa de Boquillas (0.4 mm vs. 0.2 mm)

### 4.1 Prueba Inicial con Boquilla de 0.4 mm
Se realizó una primera impresión de prueba utilizando una boquilla estándar de **0.4 mm** para validar el comportamiento de los soportes y las proporciones del ensamble. Si bien la pieza se fabricó en menor tiempo, las líneas de capa resultaron notorias sobre las facciones del rostro

### 4.2 Impresión Definitiva con Boquilla de 0.2 mm
Para maximizar el detalle superficial del escaneo, la fabricación final se ejecutó con una boquilla de **0.2 mm**. Aunque el tiempo de impresión aumentó considerablemente respecto a la boquilla de 0.4 mm, el acabado superficial resultó notablemente superior, definiendo con claridad los rasgos faciales y reduciendo el escalonado entre capas

**Comparativa de Resultados** <br>
![Impresion boquillas](./img_escaner/boquillas.png){ width=35% }
<br>

> **Nota de Aclaración:** El archivo ZIP no se adjunta debido a que excede el tamaño máximo permitido
