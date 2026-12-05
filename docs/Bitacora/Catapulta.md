---
titulo: "Diseño, Escalamiento y Fabricación de Catapulta en 3D"
autor: "Andrea Paola Carmona Casiano"
---

# Diseño, Escalamiento y Fabricación de Catapulta en 3D

## 1. Modelo Base y Diseño CAD en SolidWorks

### 1.1 Modelo de Referencia
El punto de partida para este proyecto fue un modelo tridimensional de referencia disponible en línea, a partir del cual se analizó la geometría general, la distribución de cargas y el funcionamiento mecánico de la catapulta

### 1.2 Modelado Individual en SolidWorks 
1. **Modelado de Componentes por Separado:** Tomando como guía el diseño base, se modeló cada una de las piezas de forma independiente en **SolidWorks**, cuidando las tolerancias de unión entre la estructura y los elementos móviles <br>
2. **Exportación a Malla:** Una vez finalizadas y verificadas las piezas individuales, cada archivo fue exportado en formato `.STL` para su posterior preparación en el software de manufactura aditiva.

![Piezas en SolidWorks 1](./img_catapulta/solid_1.jpeg){ width=35% }

---

## 2. Acondicionamiento y Escalamiento en Bambu Studio

Los archivos `.STL` se importaron en **Bambu Studio** para configurar las dimensiones finales, orientación y distribución de impresión:

1. **Prueba Inicial y Ajuste de Escala:** Inicialmente se imprimió un prototipo utilizando las dimensiones originales diseñadas en SolidWorks; sin embargo, el tamaño resultante era demasiado reducido para la aplicación requerida. Para corregir esto, se aplicó un escalamiento directo dentro del slicer:
   - **Dos piezas/conjuntos** se escalaron al **135%**.
   - **Una pieza/conjunto** se escaló al **110%**.
2. **Aplicación de Simetría (Mirror):** Para las piezas que requerían contraparte simétrica (lados izquierdo y derecho de la estructura), se utilizó directamente la herramienta de espejeado (*Mirror*) en Bambu Studio, optimizando el flujo de trabajo sin necesidad de duplicar archivos desde CAD.
3. **Organización por Tandas y Colores:** Las piezas se agruparon en distintas placas y tandas de impresión, separando los componentes estructurales de los elementos del mecanismo y utilizando distintos colores de filamento para diferenciar cada subsistema.

![Preparación en Bambu Studio 1](./img_catapulta/bambu_1.jpeg){ width=35% }

---

## 3. Proceso de Fabricación (Impresión 3D)

Las piezas se imprimieron en 3D (con filamento) en impresoras Bambu Lab, siguiendo los lotes que ya estaban configurados.

![Impresión en proceso 1](./img_catapulta/imprimiendo_1.jpeg){ width=35% }
![Impresión en proceso 2](./img_catapulta/imprimiendo_2.jpeg){ width=35% }

Una vez concluidos los ciclos de impresión, se obtuvieron los distintos lotes de componentes correspondientes a la base, soportes, brazo lanzador (cuchara) y piezas de unión.

![Piezas impresas 1](./img_catapulta/piezas_listas_1.jpeg){ width=35% }

---

## 4. Fallas Detectadas y Mejoras Implementadas

Durante las etapas de fabricación y pruebas de funcionamiento se presentaron dos tipos de incidencias que requirieron diagnóstico y ajuste:

### 4.1 Falla de Detección de Filamento en Impresión
- **Problema:** Durante una de las tandas de impresión, la impresora dejó de reconocer el suministro de filamento a mitad del proceso y detuvo la extrusión, dejando varias piezas incompletas.
- **Solución:** Se verificó la alimentación del carrete/sensor y se reimprimieron los componentes afectados desde cero.

![Piezas incompletas por falla de filamento](./img_catapulta/falla_impresion.jpeg){ width=35% }

### 4.2 Fractura Mecánica en Ensamble y Operación
- **Problema 1 (Exceso de fuerza en el armado):** Al realizar el ensamble a presión de los componentes, se aplicó demasiada fuerza en una de las uniones, provocando la fractura de una pieza.
- **Problema 2 (Fragilidad del tope e impacto):** Algunas piezas presentaron fragilidad estructural durante el accionamiento normal del mecanismo. Al romperse el **tope** encargado de frenar el recorrido, el brazo de la catapulta (cuchara) continuó su trayectoria e impactó directamente contra la estructura de soporte, provocando la fractura de **dos soportes**, **dos brazos de catapulta** y la pieza de soporte del tope.

> **Corrección Aplicada:** Para eliminar la fragilidad en las zonas sometidas a impacto y tensión, se modificaron los parámetros de laminado en **Bambu Studio** incrementando el **número de paredes (perímetros)** en el tope y piezas críticas, logrando una mayor rigidez y resistencia mecánica. Asimismo, se volvió a aplicar la simetría directa en el slicer para reponer las piezas dañadas.

![Piezas rotas durante pruebas y ensamble](./img_catapulta/piezas_rotas.jpeg){ width=35% }

---

## 5. Ensamble Final y Resultados

Con las piezas reforzadas e impresas correctamente, se procedió al armado completo de la catapulta, verificando el libre movimiento del brazo lanzador, la firmeza de los soportes laterales y la correcta absorción de impacto por parte del tope.

![Catapulta armada](./img_catapulta/armada.jpeg){ width=35% }

## Entrega Final
![Fin](./img_catapulta/fin.jpeg){ width=35% } <br>

[*Prueba de distancia*](./img_catapulta/distancia.mp4) <br>
[*Guerrita con catapultas*](./img_catapulta/guerrita.mp4) <br>

[**Descargar Archivos de la Catapulta (.ZIP)**](./ZIPS/Catapulta.zip)
