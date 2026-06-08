# OpenMP — Integración Numérica: Determinación del número óptimo de threads

## Descripción del problema

La integración numérica por el método de Riemann aproxima el área bajo una curva dividiendo el intervalo en `N` subintervalos (pasos) y sumando las áreas de los rectángulos resultantes. A mayor número de pasos, mayor precisión en la aproximación de π.

Con OpenMP, esta suma se paraleliza distribuyendo los pasos entre múltiples threads. El objetivo de este experimento es determinar el **número óptimo de threads** para minimizar el tiempo de ejecución en distintos equipos.

El valor calculado converge a:

```
π ≈ 3.14159265358979...
```

---

## Especificaciones de los equipos

<table>
  <thead>
    <tr>
      <th>Integrante</th>
      <th>SO</th>
      <th>Procesador</th>
      <th>Cores</th>
      <th>Threads</th>
      <th>Frecuencia</th>
      <th>RAM</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Alejandro</td>
      <td>macOS</td>
      <td>Apple M4</td>
      <td>10</td>
      <td>10</td>
      <td>1.811 GHz</td>
      <td>16 GB</td>
    </tr>
    <tr>
      <td>Estefanía</td>
      <td>Windows</td>
      <td>Intel Core i7 11th Gen</td>
      <td>4</td>
      <td>8</td>
      <td>3.3 GHz</td>
      <td>32 GB</td>
    </tr>
    <tr>
      <td>Miranda</td>
      <td>macOS</td>
      <td>Apple M1</td>
      <td>8</td>
      <td>8</td>
      <td>1.295 GHz</td>
      <td>8 GB</td>
    </tr>
    <tr>
      <td>Sofía</td>
      <td>macOS</td>
      <td>Apple M2</td>
      <td>8</td>
      <td>8</td>
      <td>1.157 GHz</td>
      <td>8 GB</td>
    </tr>
  </tbody>
</table>

---

## Resultados experimentales

### Alejandro — Apple M4 · 10 cores · 1×10¹¹ pasos

<table>
  <thead>
    <tr><th>Threads</th><th>π calculado</th><th>Tiempo (s)</th></tr>
  </thead>
  <tbody>
    <tr><td>10</td><td>3.14159265358942</td><td>12.870</td></tr>
    <tr><td>20</td><td>3.14159265358977</td><td>12.078</td></tr>
    <tr><td>30</td><td>3.14159265358976</td><td>12.186</td></tr>
    <tr><td>40</td><td>3.14159265358976</td><td>12.178</td></tr>
    <tr><td>50</td><td>3.14159265358979</td><td>12.222</td></tr>
    <tr><td>60</td><td>3.14159265358979</td><td>12.192</td></tr>
    <tr><td>70</td><td>3.14159265358979</td><td>12.264</td></tr>
    <tr><td>80</td><td>3.14159265358979</td><td>12.548</td></tr>
    <tr><td>90</td><td>3.14159265358979</td><td>12.228</td></tr>
    <tr><td>100</td><td>3.14159265358979</td><td>13.494</td></tr>
  </tbody>
</table>

**Thread óptimo: 20** — tiempo mínimo de 12.078 s. Los tiempos son muy estables en todo el rango porque el volumen de cómputo (1×10¹¹ pasos) domina sobre el overhead de sincronización.

---

### Estefanía — Intel Core i7 11th Gen · 4 cores · 8 threads lógicos · 1×10⁹ pasos

<table>
  <thead>
    <tr><th>Threads</th><th>π calculado</th><th>Tiempo (s)</th></tr>
  </thead>
  <tbody>
    <tr><td>10</td><td>3.14159265358983</td><td>28.824</td></tr>
    <tr><td>20</td><td>3.14159265358986</td><td>18.599</td></tr>
    <tr><td>30</td><td>3.14159265358984</td><td>15.342</td></tr>
    <tr><td>40</td><td>3.14159265358977</td><td>11.579</td></tr>
    <tr><td>50</td><td>3.14159265358979</td><td>10.042</td></tr>
    <tr><td>60</td><td>3.14159265358979</td><td>7.895</td></tr>
    <tr><td>70</td><td>3.14159265358981</td><td>7.200</td></tr>
    <tr><td>80</td><td>3.14159265358983</td><td>6.901</td></tr>
    <tr><td>90</td><td>3.14159265358981</td><td>6.261</td></tr>
    <tr><td>100</td><td>3.14159265358980</td><td>7.403</td></tr>
    <tr><td>110</td><td>3.14159265358980</td><td>6.296</td></tr>
    <tr><td>120</td><td>3.14159265358979</td><td>6.255</td></tr>
  </tbody>
</table>

**Thread óptimo: 90** — tiempo mínimo de 6.261 s. La mejora es la más pronunciada del grupo (~78% de reducción), gracias al Hyper-Threading de Intel.

---

### Miranda — Apple M1 · 8 cores · 3×10⁹ pasos

<table>
  <thead>
    <tr><th>Threads</th><th>π calculado</th><th>Tiempo (s)</th></tr>
  </thead>
  <tbody>
    <tr><td>10</td><td>3.14159265358981</td><td>6.283</td></tr>
    <tr><td>20</td><td>3.14159265358979</td><td>4.582</td></tr>
    <tr><td>30</td><td>3.14159265358979</td><td>4.371</td></tr>
    <tr><td>40</td><td>3.14159265358979</td><td>3.624</td></tr>
    <tr><td>50</td><td>3.14159265358979</td><td>3.330</td></tr>
    <tr><td>60</td><td>3.14159265358981</td><td>3.121</td></tr>
    <tr><td>70</td><td>3.14159265358982</td><td>2.967</td></tr>
    <tr><td>80</td><td>3.14159265358983</td><td>2.884</td></tr>
    <tr><td>90</td><td>3.14159265358982</td><td>2.772</td></tr>
    <tr><td>100</td><td>3.14159265358983</td><td>2.739</td></tr>
  </tbody>
</table>

**Thread óptimo: 100** — tiempo mínimo de 2.739 s. A pesar de tener 8 cores físicos, el M1 sigue mejorando progresivamente, lo que indica que su scheduler maneja bien la sobresuscripción en cargas de cómputo puro.

---

### Sofía — Apple M2 · 8 cores · 8×10⁹ pasos

<table>
  <thead>
    <tr><th>Threads</th><th>π calculado</th><th>Tiempo (s)</th></tr>
  </thead>
  <tbody>
    <tr><td>10</td><td>3.14159265358978</td><td>9.357</td></tr>
    <tr><td>20</td><td>3.14159265358975</td><td>8.094</td></tr>
    <tr><td>30</td><td>3.14159265358979</td><td>7.642</td></tr>
    <tr><td>40</td><td>3.14159265358979</td><td>7.228</td></tr>
    <tr><td>50</td><td>3.14159265358977</td><td>6.923</td></tr>
    <tr><td>60</td><td>3.14159265358977</td><td>6.802</td></tr>
    <tr><td>70</td><td>3.14159265358977</td><td>6.763</td></tr>
    <tr><td>80</td><td>3.14159265358978</td><td>6.528</td></tr>
    <tr><td>90</td><td>3.14159265358979</td><td>6.330</td></tr>
    <tr><td>100</td><td>3.14159265358979</td><td>6.241</td></tr>
  </tbody>
</table>

**Thread óptimo: 100** — tiempo mínimo de 6.241 s. Comportamiento similar al M1, con mejora sostenida en todo el rango probado.

---

## Gráfica comparativa: threads vs tiempo de ejecución

> **Nota:** Cada integrante usó un número de pasos distinto, por lo que los tiempos absolutos no son directamente comparables entre equipos. La gráfica muestra la tendencia de escalabilidad de cada equipo.

![Gráfica de rendimiento](pi_parallel/wiki-assets/grafica.png)

---

## Análisis comparativo

<table>
  <thead>
    <tr>
      <th>Integrante</th>
      <th>Cores físicos</th>
      <th>Threads probados</th>
      <th>Thread óptimo</th>
      <th>Tiempo mínimo</th>
      <th>Reducción vs 10 threads</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Alejandro</td>
      <td>10</td>
      <td>10–100</td>
      <td>20</td>
      <td>12.078 s</td>
      <td>~6%</td>
    </tr>
    <tr>
      <td>Estefanía</td>
      <td>4 (8 lógicos)</td>
      <td>10–120</td>
      <td>90</td>
      <td>6.261 s</td>
      <td>~78%</td>
    </tr>
    <tr>
      <td>Miranda</td>
      <td>8</td>
      <td>10–100</td>
      <td>100</td>
      <td>2.739 s</td>
      <td>~56%</td>
    </tr>
    <tr>
      <td>Sofía</td>
      <td>8</td>
      <td>10–100</td>
      <td>100</td>
      <td>6.241 s</td>
      <td>~33%</td>
    </tr>
  </tbody>
</table>

**Observaciones:**

- **Estefanía** presenta la mayor mejora relativa gracias al Hyper-Threading de Intel: la CPU puede ejecutar dos threads por core físico simultáneamente, lo que permite escalar más allá de los 4 cores físicos.
- **Miranda y Sofía** (M1 y M2) muestran mejora sostenida y suave hasta 100 threads, consistente con la arquitectura de eficiencia energética de Apple Silicon.
- **Alejandro** (M4) mantiene tiempos muy estables. Con 1×10¹¹ pasos el trabajo por thread es tan grande que el overhead de gestión es despreciable y el cuello de botella es el cómputo puro.
- En todos los equipos, usar más threads que cores físicos **sí produce mejoras**, lo que indica que OpenMP y el SO distribuyen eficientemente la carga.

---

## Evidencia de ejecución paralela

### Estefanía — Windows Resource Monitor
`pi_parallel.exe` al 83.91% de CPU promedio con 37 CPUs activas y 20 threads.

![Monitor Estefania](pi_parallel/wiki-assets/monitor_estefania.jpeg)

### Sofía — macOS Activity Monitor
`pi_parallel` con 724.5% de CPU y 100 threads activos.

![Monitor Sofía](pi_parallel/wiki-assets/monitor-sofia.jpeg)

### Miranda — macOS Activity Monitor
`pi_parallel` con 773.1% de CPU y 100 threads activos.

![Monitor Miranda](pi_parallel/wiki-assets/monitor-miranda.jpeg)

### Alejandro — macOS Activity Monitor
`pi_omp` con 936.0% de CPU y 100 threads activos, confirmando uso máximo del M4.

![Monitor Alejandro](pi_parallel/wiki-assets/monitor-alejandro.jpeg)

---

## Conclusión

El número óptimo de threads para la integración numérica con OpenMP **depende de la arquitectura del procesador** y del tamaño del problema:

- Para procesadores Intel con Hyper-Threading, se recomienda probar con valores entre 8× y 16× el número de cores físicos.
- Para Apple Silicon (M1/M2/M4), el punto óptimo dentro del rango probado tiende a estar en valores altos (80–100 threads), con ganancias decrecientes pero sostenidas.
- Como regla práctica: **comenzar con 2× el número de threads lógicos** y escalar hasta encontrar el punto de inflexión en la curva tiempo–threads.

---

## Transformación de imágenes con OpenMP — Paralelización a nivel de tareas

### Descripción del problema

En esta actividad se aplicaron **6 transformaciones** sobre tres imágenes de gran formato (más de 2000×2000 píxeles en formato `.bmp`), paralelizando el proceso a nivel de tareas con OpenMP usando 6, 12 y 18 threads:

1. Inversión horizontal en escala de grises
2. Inversión vertical en escala de grises
3. Desenfoque con kernel definido en escala de grises
4. Inversión horizontal a color
5. Inversión vertical a color
6. Desenfoque con kernel definido a color

Cada transformación se asignó como una tarea independiente (`#pragma omp task`), permitiendo que los threads disponibles las ejecuten en paralelo.

---

### Especificaciones de los equipos

<table>
  <thead>
    <tr>
      <th>Integrante</th>
      <th>SO</th>
      <th>Procesador</th>
      <th>Cores</th>
      <th>Threads</th>
      <th>Frecuencia</th>
      <th>RAM</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Estefanía</td>
      <td>Windows</td>
      <td>Intel Core i7 11th Gen</td>
      <td>4</td>
      <td>8</td>
      <td>3.3 GHz</td>
      <td>32 GB</td>
    </tr>
    <tr>
      <td>Miranda</td>
      <td>macOS</td>
      <td>Apple M1</td>
      <td>8</td>
      <td>8</td>
      <td>1.295 GHz</td>
      <td>8 GB</td>
    </tr>
    <tr>
      <td>Sofía</td>
      <td>macOS</td>
      <td>Apple M2</td>
      <td>8</td>
      <td>8</td>
      <td>1.157 GHz</td>
      <td>8 GB</td>
    </tr>
    <tr>
      <td>Kong</td>
      <td>macOS</td>
      <td>Apple M4</td>
      <td>10</td>
      <td>10</td>
      <td>1.811 GHz</td>
      <td>16 GB</td>
    </tr>
  </tbody>
</table>

---

### Resultados experimentales

Tiempo total de procesamiento de las 6 transformaciones sobre las 3 imágenes.

<table>
  <thead>
    <tr>
      <th>Integrante</th>
      <th>6 threads (s)</th>
      <th>12 threads (s)</th>
      <th>18 threads (s)</th>
      <th>Mejor configuración</th>
      <th>Reducción</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Estefanía</td>
      <td>21.23</td>
      <td>19.29</td>
      <td>19.01</td>
      <td>18 threads</td>
      <td>10.46%</td>
    </tr>
    <tr>
      <td>Miranda</td>
      <td>39.41</td>
      <td>37.89 </td>
      <td>37.57</td>
      <td>18 threads</td>
      <td>4.67%</td>
    </tr>
    <tr>
      <td>Sofía</td>
      <td>35.1</td>
      <td>36.1</td>
      <td>36.2</td>
      <td>6 threads</td>
      <td>4.6%</td>
    </tr>
    <tr>
      <td>Kong</td>
      <td>22.34</td>
      <td>21.45</td>
      <td>22.43</td>
      <td>12 threads</td>
      <td>3.98%</td>
    </tr>
  </tbody>
</table>

---

### Análisis por integrante

#### Estefanía — Intel Core i7 11th Gen · Windows

Con 6 threads se obtuvo un tiempo de 21.23 s, mejorando progresivamente hasta 19.01 s con 18 threads. Esto representa una reducción aproximada del 10.46%, lo que indica una mejora moderada en el rendimiento. Este comportamiento es consistente con arquitecturas Intel como el Core i7 de 11ª generación, donde el Hyper-Threading permite aprovechar mejor la ejecución concurrente al manejar múltiples hilos por núcleo. Sin embargo, el beneficio adicional disminuye conforme aumenta el número de threads, debido al overhead de paralelización y la competencia por recursos compartidos como caché y memoria.

**Monitoreo del sistema — 6 threads**
<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/0be4ddad-596d-4a43-b170-66f65d7668ec" />

**Monitoreo del sistema — 12 threads**
<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/96339848-70bd-4e62-b40d-9b238b9a5f3c" />

**Monitoreo del sistema — 18 threads**
<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/04074521-7729-4860-994c-14b016a912b1" />
---

#### Miranda — Apple M1 · macOS

Mejora ligera de 39.41 s a 37.57 s conforme aumentan los threads, lo que representa una reducción aproximada del 4.67%. El sistema muestra cierta capacidad para aprovechar la paralelización a nivel de tareas; sin embargo, las ganancias son moderadas, lo que sugiere la presencia de sobrecostos asociados a la gestión de hilos, acceso a memoria o secciones del código que no son completamente paralelizables.
En el caso del equipo con macOS y Apple M1 (8 núcleos, 8 GB de RAM), este comportamiento es esperado, ya que, aunque cuenta con una arquitectura eficiente y múltiples núcleos, no utiliza Hyper-Threading, a diferencia de algunos procesadores Intel. Además, su diseño de núcleos de rendimiento y eficiencia puede influir en el escalamiento, limitando las ganancias al incrementar el número de hilos.

**Monitoreo del sistema — 6 threads**
<img width="1600" height="1214" alt="image" src="https://github.com/user-attachments/assets/bc442bd9-d8b6-4c20-9680-5948e590eebd" />

**Monitoreo del sistema — 12 threads**
<img width="1600" height="1214" alt="image" src="https://github.com/user-attachments/assets/d1640459-8cde-4a60-b023-d39d68c0ff8f" />

**Monitoreo del sistema — 18 threads**
<img width="1600" height="1214" alt="image" src="https://github.com/user-attachments/assets/8f56e78a-7f98-46a1-a78c-56fc7e80031a" />

---

#### Sofía — Apple M2 · macOS

En el caso de Sofía, el mejor tiempo se obtuvo con 6 threads (35.1 s), mientras que al incrementar a 12 y 18 threads el tiempo aumentó ligeramente (36.1 s y 36.2 s). Esto indica que no hubo mejora por paralelización, sino un decremento en el rendimiento, probablemente debido al overhead de gestión de hilos y la competencia por recursos. Este comportamiento es consistente con arquitecturas Apple Silicon (M2), donde el incremento de threads no siempre se traduce en mejor desempeño, especialmente cuando la carga de trabajo o el acceso a memoria limitan el escalamiento.

**Monitoreo del sistema — 6 threads**
<img width="1600" height="1040" alt="image" src="https://github.com/user-attachments/assets/0ae23c5e-4af1-4ea9-803e-984010f8c2de" />

**Monitoreo del sistema — 12 threads**
<img width="1600" height="1040" alt="image" src="https://github.com/user-attachments/assets/83902476-c58b-4098-9572-9b1bf5c29314" />

**Monitoreo del sistema — 18 threads**
<img width="1600" height="1040" alt="image" src="https://github.com/user-attachments/assets/d1a2c8ce-244d-4d7d-8dc2-8221393213bc" />

---

#### Kong — Apple M4 · macOS

El mejor desempeño se obtuvo con 12 threads (21.45 s), logrando una reducción aproximada del 3.98% respecto al tiempo inicial con 6 threads. Sin embargo, al aumentar a 18 threads el tiempo empeora (22.43 s), lo que indica que existe un punto óptimo de paralelización. Este comportamiento sugiere la presencia de overhead por exceso de hilos y competencia por recursos, donde agregar más threads ya no aporta beneficios e incluso degrada el rendimiento, aun considerando que el equipo cuenta con un procesador más reciente (Apple M4).

**Monitoreo del sistema — 6 threads**
![Monitor Kong 6 threads](photoshop/wiki-assets/kong/6.png)

**Monitoreo del sistema — 12 threads**
![Monitor Kong 12 threads](photoshop/wiki-assets/kong/12.png)

**Monitoreo del sistema — 18 threads**
![Monitor Kong 18 threads](photoshop/wiki-assets/kong/18.png)

---

### Comparativa general

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/13edc6ef-eedd-4b86-927b-bf0ef16de82a" />


---

### Conclusión

A partir de los resultados obtenidos, se observa que la paralelización mediante OpenMP permite mejorar el rendimiento, pero su efectividad depende significativamente de la arquitectura del procesador y del número de threads utilizados.

En el caso del equipo con Intel Core i7 de 11ª generación, se logró la mayor mejora (~10.46%), evidenciando un mejor aprovechamiento de la ejecución concurrente gracias al Hyper-Threading, que permite manejar múltiples hilos por núcleo de manera más eficiente. Sin embargo, incluso en este caso, el beneficio disminuye conforme aumenta el número de threads debido al overhead de sincronización y la competencia por recursos.

Por otro lado, en los equipos con Apple Silicon (M1, M2 y M4), el comportamiento fue más variable. El M1 mostró una mejora moderada (~4.67%), mientras que el M2 no presentó mejoras, e incluso empeoró el rendimiento al incrementar los threads. En el caso del M4, se identificó un punto óptimo en 12 threads, después del cual el desempeño disminuye. Esto confirma que en estas arquitecturas, el escalamiento no es lineal y puede verse limitado por factores como la arquitectura híbrida de núcleos, la ausencia de Hyper-Threading y el acceso a memoria.

En conjunto, los resultados demuestran que incrementar el número de threads no garantiza una mejora en el rendimiento. Existe un punto a partir del cual el costo de gestionar la paralelización supera los beneficios, por lo que es fundamental identificar el número óptimo de threads para cada sistema y tipo de carga de trabajo.

---

## BMP Parallel Studio — Procesamiento paralelo de imágenes BMP con OpenMP y MPI

### Introducción y contexto

En la computación de alto rendimiento (HPC), el procesamiento de imágenes a gran escala representa un reto computacional clásico. Las imágenes digitales de alta resolución (como los archivos BMP de 24 bits utilizados en este proyecto, con tamaños de entre 12 y 23 MB cada uno) requieren la manipulación de millones de píxeles individuales estructurados en canales RGB. Al aplicar filtros espaciales que involucran convoluciones y transformaciones geométricas complejas (como Box Blur con kernels de tamaño $N$, o inversiones horizontales y verticales), la complejidad algorítmica escala linealmente con el área de la imagen ($O(\text{ancho} \times \text{alto})$) y con el tamaño del kernel ($O(k^2)$).

Para resolver este cuello de botella y reducir significativamente los tiempos de procesamiento de lotes de imágenes, este proyecto implementa un enfoque híbrido de paralelización:

1. **Paralelismo de Memoria Compartida (OpenMP)**:
   - Se utiliza para la ejecución local.
   - Permite que múltiples núcleos del procesador compartan la memoria RAM local sin latencia de red.
   - Implementa paralelización a nivel de secciones (`#pragma omp parallel sections`), donde cada filtro se ejecuta de manera independiente y simultánea en un hilo (thread) de ejecución diferente sobre la misma imagen cargada en memoria, minimizando el overhead de lectura.

2. **Paralelismo de Memoria Distribuida (MPI)**:
   - Se utiliza para la ejecución en cluster.
   - Permite la comunicación a través del paso de mensajes entre distintas máquinas virtuales (VMs) conectadas por red sobre un sistema de archivos distribuido (NFS).
   - Divide la carga de trabajo asignando diferentes imágenes de un lote de forma balanceada a diferentes nodos de procesamiento. Esto supera las limitaciones de CPU y memoria de un único host físico.

---

### Descripción del proyecto

**BMP Parallel Studio** es una aplicación para el procesamiento paralelo de imágenes en formato BMP. Combina un backend en C con paralelización a nivel de tareas (OpenMP) y distribución en cluster (MPI), con una interfaz gráfica en Python (PySide6) que permite al usuario cargar, configurar y ejecutar el procesamiento de forma visual.

El sistema soporta el procesamiento de imágenes BMP por ejecución y aplica hasta **6 transformaciones** distintas de forma concurrente.

---

### Objetivo

Permitir que el usuario cargue imágenes BMP de 24 bits, seleccione uno o varios filtros de transformación y procese el lote completo desde la interfaz gráfica, aprovechando la paralelización con OpenMP (local) o la distribución en cluster con MPI (remoto).

---

### Estructura del proyecto

```
proyecto/
├── gui/                            # Interfaz gráfica (Python + PySide6)
│   ├── main.py                     # Punto de entrada de la aplicación
│   ├── main_window.py              # Ventana principal, validaciones y ejecución
│   ├── about_dialog.py             # Diálogo modal "Acerca de"
│   └── styles.qss                  # Hoja de estilos Qt (apariencia visual)
├── core/                           # Capa de integración Python → C
│   └── backend_wrapper.py          # Wrapper: construye comandos, ejecuta binario, parsea resultado
├── c_backend/                      # Backend de procesamiento en C
│   ├── src/
│   │   ├── bmp_processor.c         # Procesador OpenMP (local)
│   │   └── bmp_processor_mpi.c     # Procesador MPI (cluster)
│   ├── include/
│   │   ├── bmp_filters_core.h      # Filtros: vg, vc, dc
│   │   └── bmp_filters_extended.h  # Filtros: hg, hc, dg + utilidades
│   └── bin/                        # Binarios compilados (generados)
├── img/                            # Imágenes BMP de entrada
├── outputs/                        # Carpeta de salida por defecto
├── commands.md                     # Guía paso a paso para configurar cluster MPI
├── master_setup.md                 # Setup específico para el nodo maestro
├── nodes_setup.md                  # Setup específico para los nodos worker
├── logo_tec.png                    # Logo institucional (mostrado en GUI)
├── logo.webp                       # Logo adicional del proyecto
├── .gitignore                      # Exclusiones de Git
└── README.md                       # Documentación general del proyecto
```

---

### Stack tecnológico

<table>
  <thead>
    <tr>
      <th>Capa</th>
      <th>Tecnología</th>
      <th>Propósito</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Backend local</td>
      <td>C + OpenMP</td>
      <td>Procesamiento paralelo de filtros BMP por secciones</td>
    </tr>
    <tr>
      <td>Backend distribuido</td>
      <td>C + MPI (OpenMPI)</td>
      <td>Distribución de tareas en cluster de máquinas</td>
    </tr>
    <tr>
      <td>Interfaz gráfica</td>
      <td>Python 3.10+ + PySide6</td>
      <td>Carga de imágenes, selección de filtros, ejecución y resultados</td>
    </tr>
    <tr>
      <td>Integración</td>
      <td>subprocess (Python)</td>
      <td>Wrapper que traduce la solicitud GUI a línea de comandos</td>
    </tr>
    <tr>
      <td>Estilos</td>
      <td>QSS (Qt Style Sheets)</td>
      <td>Apariencia visual de la aplicación</td>
    </tr>
  </tbody>
</table>

---

### Requisitos del sistema

- Python 3.10 o superior
- PySide6 (`pip install PySide6`)
- Compilador C con soporte OpenMP (gcc con `-fopenmp`)
- OpenMPI (`openmpi-bin`, `libopenmpi-dev`) — solo para modo cluster
- SSH sin contraseña entre nodos — solo para modo cluster

---

### Las 6 transformaciones implementadas

<table>
  <thead>
    <tr>
      <th>Código</th>
      <th>Nombre</th>
      <th>Función C</th>
      <th>Header</th>
      <th>Descripción</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>vg</code></td>
      <td>Inversión vertical gris</td>
      <td><code>inv_img()</code></td>
      <td><code>bmp_filters_core.h</code></td>
      <td>Voltea la imagen verticalmente y convierte a escala de grises con luminancia perceptual</td>
    </tr>
    <tr>
      <td><code>vc</code></td>
      <td>Inversión vertical color</td>
      <td><code>inv_img_color()</code></td>
      <td><code>bmp_filters_core.h</code></td>
      <td>Voltea la imagen verticalmente conservando los canales RGB originales</td>
    </tr>
    <tr>
      <td><code>hg</code></td>
      <td>Espejo horizontal gris</td>
      <td><code>inv_img_grey_horizontal()</code></td>
      <td><code>bmp_filters_extended.h</code></td>
      <td>Refleja horizontalmente (izquierda ↔ derecha) y convierte a escala de grises</td>
    </tr>
    <tr>
      <td><code>hc</code></td>
      <td>Espejo horizontal color</td>
      <td><code>inv_img_color_horizontal()</code></td>
      <td><code>bmp_filters_extended.h</code></td>
      <td>Refleja horizontalmente conservando colores originales</td>
    </tr>
    <tr>
      <td><code>dg</code></td>
      <td>Desenfoque gris</td>
      <td><code>desenfoque()</code></td>
      <td><code>bmp_filters_extended.h</code></td>
      <td>Box blur separable en dos pasadas sobre imagen convertida a gris</td>
    </tr>
    <tr>
      <td><code>dc</code></td>
      <td>Desenfoque color</td>
      <td><code>desenfoque_color()</code></td>
      <td><code>bmp_filters_core.h</code></td>
      <td>Box blur separable en dos pasadas conservando los canales RGB</td>
    </tr>
  </tbody>
</table>

**Fórmula de luminancia perceptual** (usada en `vg`, `hg`, `dg`):

```
gray = 0.21 × R + 0.72 × G + 0.07 × B
```

**Algoritmo de desenfoque (box blur separable):**
- **Pasada 1 — Horizontal:** promedia `kernel_size` píxeles consecutivos en cada fila.
- **Pasada 2 — Vertical:** promedia `kernel_size` píxeles consecutivos en cada columna sobre el resultado de la pasada 1.
- El radio efectivo es `k = kernel_size / 2` píxeles a cada lado del centro.
- El kernel debe ser un entero positivo e impar.

---

### Backend C — Procesador OpenMP (`bmp_processor.c`)

Este archivo implementa el procesamiento local de imágenes BMP con paralelización a nivel de secciones OpenMP.

**Configuración global:**

```c
#define NUM_THREADS 18
#define MAX_IMAGES  200
#define MAX_PATH_LEN 1024
```

**Estructura `FilterSelection`:** almacena banderas booleanas para los 6 filtros, parseadas desde el argumento `--filters` del CLI.

**Flujo principal (`main`):**

1. Parseo de argumentos CLI: `--output`, `--filters`, `--kernel-gray`, `--kernel-color`, y rutas de imágenes.
2. Validación de entradas: extensión `.bmp`, existencia de carpeta de salida, kernels impares.
3. Configura OpenMP con `omp_set_num_threads(18)` e inicia cronómetro.
4. Para cada imagen, ejecuta los 6 filtros en **secciones paralelas** (`#pragma omp parallel sections`), donde cada sección es independiente.
5. Imprime `TOTAL_TIME=<valor>` y `OUTPUT_DIR=<ruta>` por `stdout` para que Python lo parsee.

**Funciones utilitarias:**

<table>
  <thead>
    <tr><th>Función</th><th>Propósito</th></tr>
  </thead>
  <tbody>
    <tr><td><code>print_usage()</code></td><td>Muestra ayuda de uso del programa</td></tr>
    <tr><td><code>is_valid_kernel()</code></td><td>Valida que el kernel sea positivo e impar</td></tr>
    <tr><td><code>directory_exists()</code></td><td>Verifica existencia de un directorio con <code>stat()</code></td></tr>
    <tr><td><code>ensure_directory()</code></td><td>Crea la carpeta de salida si no existe</td></tr>
    <tr><td><code>ends_with_bmp()</code></td><td>Valida extensión <code>.bmp</code> (case-insensitive)</td></tr>
    <tr><td><code>file_basename()</code></td><td>Extrae nombre de archivo sin directorios</td></tr>
    <tr><td><code>build_output_path()</code></td><td>Construye ruta de salida: <code>&lt;output_dir&gt;/&lt;nombre&gt;_&lt;sufijo&gt;.bmp</code></td></tr>
    <tr><td><code>parse_filters()</code></td><td>Convierte cadena <code>"vg,dc,hg"</code> a flags booleanos</td></tr>
    <tr><td><code>parse_int()</code></td><td>Parser robusto de enteros para valores de kernel</td></tr>
  </tbody>
</table>

**Compilación:**

```bash
# Desde proyecto/
# Windows (MinGW):
mkdir c_backend\bin
gcc -fopenmp c_backend/src/bmp_processor.c -o c_backend/bin/para_image_parra.exe

# Linux/macOS:
mkdir -p c_backend/bin
gcc -fopenmp c_backend/src/bmp_processor.c -o c_backend/bin/para_image_parra
```

---

### Backend C — Procesador MPI (`bmp_processor_mpi.c`)

Este archivo implementa el procesamiento distribuido en cluster mediante MPI. Usa un modelo de **distribución estática por imágenes**: cada rank procesa un subconjunto de imágenes asignado por round-robin (`i % size == rank`).

**Constantes:**

```c
#define MAX_IMAGES  200
#define MAX_PATH_LEN 1024
#define BUF_SIZE    4096
#define NODE_NAME_LEN 256
```

**Flujo principal (`main`):**

1. `MPI_Init_thread()` con nivel `MPI_THREAD_SERIALIZED`.
2. `MPI_Gather()` recoge los nombres de nodo de todos los ranks.
3. Solo rank 0 parsea y valida los argumentos CLI.
4. `MPI_Bcast()` difunde a todos los ranks: `output_dir`, kernels, filtros e imágenes.
5. Si solo hay 1 proceso MPI, ejecuta los filtros localmente de forma secuencial (fallback).
6. Si hay múltiples procesos, cada rank procesa las imágenes cuyo índice le corresponde por round-robin.
7. Cada tarea individual se cronometra y se reporta con logs estructurados.
8. `MPI_Barrier()` sincroniza todos los ranks; `MPI_Reduce()` cuenta tareas fallidas.
9. Rank 0 imprime `TOTAL_TIME`, `OUTPUT_DIR` y `MPI_BACKEND_VERSION`.

**Funciones adicionales (respecto al procesador OpenMP):**

<table>
  <thead>
    <tr><th>Función</th><th>Propósito</th></tr>
  </thead>
  <tbody>
    <tr><td><code>execute_task()</code></td><td>Ejecuta un filtro sobre una imagen; verifica existencia de E/S</td></tr>
    <tr><td><code>is_error_result()</code></td><td>Detecta si el resultado contiene <code>ERR\t</code></td></tr>
    <tr><td><code>parse_task_for_log()</code></td><td>Extrae imagen y filtro de una cadena de tarea para logging</td></tr>
    <tr><td><code>print_dispatch_log()</code></td><td>Imprime log <code>DISPATCH</code> con source/target rank, imagen y filtro</td></tr>
    <tr><td><code>print_complete_log()</code></td><td>Imprime log <code>COMPLETE</code> con rank, nodo y resultado</td></tr>
    <tr><td><code>print_image_assign_log()</code></td><td>Imprime log <code>IMAGE_ASSIGN</code> con rank, nodo, imagen y filtros</td></tr>
    <tr><td><code>wrap_result_with_meta()</code></td><td>Envuelve resultado con metadatos: nodo, imagen, filtro y tiempo</td></tr>
  </tbody>
</table>

**Formato de logs estructurados:**

```
IMAGE_ASSIGN rank=0 node=master image=/shared/proyecto/img/1.bmp filters=vg,hc
COMPLETE rank=0 node=master worker=master	image=/shared/...	filter=vg	seconds=1.234	OK	/shared/.../1_vg.bmp
TOTAL_TIME=5.678901
OUTPUT_DIR=/shared/proyecto/outputs
MPI_BACKEND_VERSION=image-distribution-v2
```

**Compilación:**

```bash
# Desde proyecto/
mkdir -p c_backend/bin
mpicc -fopenmp c_backend/src/bmp_processor_mpi.c -o c_backend/bin/para_image_parra_mpi
```

**Ejecución en cluster:**

```bash
mpirun --hostfile machinefile -np 4 c_backend/bin/para_image_parra_mpi \
  --output outputs --filters vg,hc img/example.bmp

# Con filtros de desenfoque:
mpirun --hostfile machinefile -np 4 c_backend/bin/para_image_parra_mpi \
  --output outputs --filters vg,hc,dg,dc --kernel-gray 3 --kernel-color 3 img/example.bmp
```

---

### Filtros — `bmp_filters_core.h`

Header que implementa tres filtros como funciones `static` incluidas directamente en `bmp_processor.c`:

**Funciones de utilería:**

- `calcular_padding(ancho)` — Calcula bytes de relleno por fila BMP: `(4 - (ancho * 3) % 4) % 4`.
- `manejar_encabezado(in, out, &ancho, &alto, &offset)` — Lee los 14 bytes del file header + DIB header, los copia al archivo de salida y extrae ancho, alto y offset.

**Filtros implementados:**

1. **`inv_img(output_path, input_path)`** — Filtro `vg`: lee todas las filas convirtiendo a gris, las escribe en orden inverso (última fila primero).
2. **`inv_img_color(output_path, input_path)`** — Filtro `vc`: lee todos los píxeles separando canales B, G, R en tres arreglos, escribe filas en orden inverso con colores intactos.
3. **`desenfoque_color(input_path, output_path, kernel_size)`** — Filtro `dc`: box blur separable en dos pasadas (horizontal → vertical) sobre imagen a color. Usa tres buffers: `input_rows`, `temp_rows`, `output_rows`.

**Formato BMP asumido:** 24 bits por píxel (3 bytes: B, G, R), padding a múltiplo de 4 bytes por fila.

---

### Filtros — `bmp_filters_extended.h`

Header complementario con tres filtros adicionales y una utilidad:

**Funciones de utilería:**

- `manejar_encabezado_1()` — Duplicado de `manejar_encabezado()` para independencia de headers.

**Filtros implementados:**

1. **`inv_img_grey_horizontal(output_path, input_path)`** — Filtro `hg`: refleja horizontalmente (columnas en orden inverso) y convierte a gris. Usa arreglo lineal `pixels[fila * ancho + columna]`.
2. **`inv_img_color_horizontal(output_path, input_path)`** — Filtro `hc`: refleja horizontalmente conservando colores. Usa tres arreglos lineales separados (B, G, R).
3. **`desenfoque(input_path, output_path, kernel_size)`** — Filtro `dg`: convierte a gris in-place y luego aplica box blur separable en dos pasadas.

**Diferencia clave con `bmp_filters_core.h`:**
- Core: inversión **VERTICAL** (filas en orden inverso).
- Extended: inversión **HORIZONTAL** (columnas en orden inverso dentro de cada fila).

---

### Integración Python → C — `backend_wrapper.py`

Este módulo conecta la GUI (Python) con el ejecutable C. Define tres componentes principales:

#### Clase `ProcessingRequest` (dataclass)

Parámetros de una solicitud de procesamiento, construida por `MainWindow.validate_request()`:

<table>
  <thead>
    <tr><th>Atributo</th><th>Tipo</th><th>Descripción</th></tr>
  </thead>
  <tbody>
    <tr><td><code>image_paths</code></td><td><code>list[str]</code></td><td>Rutas absolutas a los archivos .bmp a procesar</td></tr>
    <tr><td><code>output_dir</code></td><td><code>str</code></td><td>Carpeta donde se guardan las imágenes procesadas</td></tr>
    <tr><td><code>filters</code></td><td><code>list[str]</code></td><td>Códigos de filtro seleccionados (ej: <code>["vg", "hg", "dc"]</code>)</td></tr>
    <tr><td><code>kernel_gray</code></td><td><code>int | None</code></td><td>Kernel para filtro <code>dg</code> (solo si <code>dg</code> activo)</td></tr>
    <tr><td><code>kernel_color</code></td><td><code>int | None</code></td><td>Kernel para filtro <code>dc</code> (solo si <code>dc</code> activo)</td></tr>
    <tr><td><code>use_mpi</code></td><td><code>bool</code></td><td>Usar cluster MPI en vez de ejecución local</td></tr>
    <tr><td><code>mpi_processes</code></td><td><code>int</code></td><td>Número de procesos MPI solicitados (default: 4)</td></tr>
    <tr><td><code>mpi_hostfile</code></td><td><code>str</code></td><td>Ruta al archivo de hosts MPI</td></tr>
    <tr><td><code>mpi_oversubscribe</code></td><td><code>bool</code></td><td>Activar flag <code>--oversubscribe</code> de mpirun</td></tr>
    <tr><td><code>mpi_map_by</code></td><td><code>str</code></td><td>Estrategia de mapeo MPI (ej: <code>"node"</code>)</td></tr>
    <tr><td><code>mpi_shared_root</code></td><td><code>str</code></td><td>Ruta raíz compartida en el cluster (ej: <code>/shared/proyecto</code>)</td></tr>
    <tr><td><code>mpi_auto_detect_nodes</code></td><td><code>bool</code></td><td>Auto-detectar nodos disponibles antes de ejecutar</td></tr>
  </tbody>
</table>

#### Clase `ProcessingResult` (dataclass)

Resultado devuelto tras una ejecución exitosa:

<table>
  <thead>
    <tr><th>Atributo</th><th>Tipo</th><th>Descripción</th></tr>
  </thead>
  <tbody>
    <tr><td><code>execution_time</code></td><td><code>float</code></td><td>Tiempo total en segundos (de <code>TOTAL_TIME=</code>)</td></tr>
    <tr><td><code>output_dir</code></td><td><code>str</code></td><td>Carpeta de salida (de <code>OUTPUT_DIR=</code>)</td></tr>
    <tr><td><code>stdout</code></td><td><code>str</code></td><td>Salida estándar completa del proceso C</td></tr>
    <tr><td><code>stderr</code></td><td><code>str</code></td><td>Salida de error del proceso C</td></tr>
    <tr><td><code>command</code></td><td><code>list[str]</code></td><td>Comando exacto ejecutado vía subprocess</td></tr>
  </tbody>
</table>

#### Clase `BackendRunner`

Traduce un `ProcessingRequest` en una llamada al ejecutable C:

1. Resuelve la ruta del ejecutable (local u MPI, con fallbacks).
2. Construye la línea de comandos: `[ejecutable, --output, --filters, --kernel-gray, --kernel-color, imágenes...]`.
3. En modo MPI: envuelve el comando con `mpirun --hostfile ... -np ...`.
4. **Auto-detección de nodos:** si `mpi_auto_detect_nodes` está activo, verifica cada host del hostfile por SSH, genera un hostfile temporal con solo los nodos vivos y ajusta `np` a los slots disponibles.
5. Ejecuta el proceso con `subprocess.Popen`, captura stdout línea a línea y parsea `TOTAL_TIME` con regex.
6. Devuelve `ProcessingResult` o lanza `BackendError`.

**Resolución de rutas del ejecutable:**

```
c_backend/bin/para_image_parra       ← local OpenMP
c_backend/bin/para_image_parra_mpi   ← cluster MPI
c_backend/para_image_parra.exe       ← fallback Windows
```

---

### Interfaz gráfica — Módulo `gui/`

#### `main.py` — Punto de entrada

Inicializa la aplicación Qt, carga la hoja de estilos `styles.qss` y muestra la ventana principal `MainWindow`. No contiene lógica de negocio.

```bash
# Ejecución desde proyecto/
python3 gui/main.py       # Linux/macOS
python gui/main.py        # Windows
```

#### `main_window.py` — Ventana principal

Archivo de mayor extensión (~1100 líneas). Contiene toda la lógica de la interfaz:

**Clases definidas:**

<table>
  <thead>
    <tr><th>Clase</th><th>Propósito</th></tr>
  </thead>
  <tbody>
    <tr><td><code>DropArea</code></td><td>Widget de drag & drop para archivos BMP. Emite señal <code>files_dropped</code></td></tr>
    <tr><td><code>ProcessingWorker</code></td><td>Worker que ejecuta <code>BackendRunner.run()</code> en un <code>QThread</code> separado</td></tr>
    <tr><td><code>ValidationResult</code></td><td>Resultado de validación: <code>ProcessingRequest</code> o mensaje de error</td></tr>
    <tr><td><code>MainWindow</code></td><td>Ventana principal que orquesta toda la UI, validaciones y ejecución</td></tr>
  </tbody>
</table>

**Layout de `MainWindow`:**

- **Panel izquierdo** (proporción 5): carga de imágenes BMP.
  - Logo institucional (`logo_tec.png`)
  - `DropArea` — zona de arrastre
  - Botones: `Agregar BMP`, `Quitar selección`, `Limpiar lista`
  - `QListWidget` con selección múltiple
  - Contador de imágenes cargadas

- **Panel derecho** (proporción 4): opciones de procesamiento.
  - Grupo `Transformaciones`: checkbox "Todas" + 6 checkboxes individuales en grid 2×3
  - Grupo `Kernels de desenfoque`: 2 spinboxes (gris y color, rango 1–999, paso 2, default 27)
  - Grupo `Ejecución MPI`: modo, procesos, hostfile, shared root, auto-detección, oversubscribe, map-by
  - Grupo `Salida y resultado`: carpeta de salida, tiempo total, logs, resumen por nodo
  - Botones: `Ejecutar` (primario), `Cancelar`

**Flujo de ejecución:**

1. Usuario carga imágenes (drag & drop o selector).
2. Selecciona filtros y configura kernels.
3. Presiona `Ejecutar`.
4. `validate_request()` verifica: ≥1 imagen, ≥1 filtro, kernels impares, carpeta válida.
5. Se crea `ProcessingWorker` en un `QThread` separado.
6. Worker llama `BackendRunner.run(request)`.
7. Al finalizar, `on_processing_finished()` muestra tiempo, logs y resumen por nodo.

**Validaciones implementadas:**

- Solo archivos `.bmp` (case-insensitive).
- Al menos una imagen cargada.
- Al menos un filtro seleccionado.
- Kernel impar y positivo para `dg`/`dc`.
- Carpeta de salida válida.
- En modo MPI: hostfile, shared root y map-by requeridos.

#### `about_dialog.py` — Diálogo "Acerca de"

Modal con información del equipo y la materia:

- Título con estilo `aboutTitle`
- Cuerpo: TC3003B, Tecnológico de Monterrey, Campus Puebla, Abril 2026
- Equipo: Estefanía Antonio Villaseca, Miranda Eugenia Colorado Arróniz, Alejandro Kong Montoya, Sofía Zugasti Delgado
- Logo institucional inferior
- Botón OK para cerrar

#### `styles.qss` — Hoja de estilos

Define la apariencia visual completa de la aplicación con un tema verde institucional:

<table>
  <thead>
    <tr><th>Elemento</th><th>Estilo principal</th></tr>
  </thead>
  <tbody>
    <tr><td><code>QMainWindow</code></td><td>Fondo <code>#f4f7f3</code> (gris verdoso claro)</td></tr>
    <tr><td><code>#card</code></td><td>Fondo blanco, borde redondeado 18px, borde sutil</td></tr>
    <tr><td><code>#dropArea</code></td><td>Fondo <code>#eef8f4</code>, borde punteado verde, altura mínima 170px</td></tr>
    <tr><td><code>#primaryButton</code></td><td>Fondo verde oscuro <code>#1e6f58</code>, texto blanco</td></tr>
    <tr><td><code>#aboutDialog</code></td><td>Fondo oscuro <code>#18312b</code>, texto blanco</td></tr>
    <tr><td><code>QGroupBox</code></td><td>Borde redondeado 14px, fondo <code>#fbfcfb</code></td></tr>
    <tr><td><code>QListWidget::item:selected</code></td><td>Fondo <code>#d7ebe2</code>, verde suave</td></tr>
  </tbody>
</table>

---

### Flujo de datos completo: GUI → Backend → Resultado

```
Usuario (GUI)
    │
    ├─ Carga BMP (drag & drop / selector)
    ├─ Selecciona filtros (vg, vc, hg, hc, dg, dc)
    ├─ Configura kernels (si dg/dc)
    ├─ Elige carpeta de salida
    │
    ▼
MainWindow.validate_request()
    │
    ▼
ProcessingRequest {image_paths, output_dir, filters, kernel_gray, kernel_color, ...}
    │
    ▼
BackendRunner.run(request)
    │
    ├─ Construye línea de comandos
    ├─ (MPI) Auto-detecta nodos disponibles
    ├─ subprocess.Popen([ejecutable, --output, --filters, ...imágenes])
    │
    ▼
Backend C (bmp_processor.c ó bmp_processor_mpi.c)
    │
    ├─ Parsea argumentos
    ├─ Procesa imágenes (OpenMP sections / MPI distribution)
    ├─ stdout: "TOTAL_TIME=0.003241\nOUTPUT_DIR=/ruta"
    │
    ▼
ProcessingResult {execution_time, output_dir, stdout, stderr, command}
    │
    ▼
MainWindow.on_processing_finished(result)
    │
    ├─ Muestra tiempo total
    ├─ Muestra logs DISPATCH/COMPLETE
    ├─ Genera resumen por nodo
    └─ QMessageBox con resultado final
```

---

### Convención de nombres de salida

Formato: `<nombre_original>_<acrónimo>.bmp`

<table>
  <thead>
    <tr><th>Entrada</th><th>Filtro</th><th>Salida</th></tr>
  </thead>
  <tbody>
    <tr><td><code>Fotoa.bmp</code></td><td><code>vg</code></td><td><code>Fotoa_vg.bmp</code></td></tr>
    <tr><td><code>Fotoa.bmp</code></td><td><code>vc</code></td><td><code>Fotoa_vc.bmp</code></td></tr>
    <tr><td><code>Fotoa.bmp</code></td><td><code>hg</code></td><td><code>Fotoa_hg.bmp</code></td></tr>
    <tr><td><code>Fotoa.bmp</code></td><td><code>hc</code></td><td><code>Fotoa_hc.bmp</code></td></tr>
    <tr><td><code>Fotoa.bmp</code></td><td><code>dg</code></td><td><code>Fotoa_dg.bmp</code></td></tr>
    <tr><td><code>Fotoa.bmp</code></td><td><code>dc</code></td><td><code>Fotoa_dc.bmp</code></td></tr>
  </tbody>
</table>

---

### Configuración del cluster MPI

El proyecto incluye tres guías de configuración para el cluster:

#### Guía general paso a paso

Cubre la configuración completa de un cluster MPI con 1 nodo maestro + 3 nodos workers sobre Ubuntu:

1. Actualizar Ubuntu
2. Instalar OpenMPI y SSH
3. Configurar hostnames (`master`, `node1`, `node2`, `node3`)
4. Asignar IPs fijas con netplan (`192.168.10.1` a `192.168.10.4`)
5. Configurar `/etc/hosts` en todas las máquinas
6. Probar conectividad con `ping`
7. Configurar SSH sin contraseña (`ssh-keygen` + `ssh-copy-id`)
8. Desactivar firewall (`ufw disable`)
9. Crear `machinefile` con slots por nodo
10. Crear y compilar programa MPI de prueba (`hello.c`)
11. Ejecutar en cluster con `mpirun --hostfile machinefile -np 8 ./hello`

#### Setup del nodo maestro

- Compilación del backend MPI para procesamiento de imágenes
- Instrucciones de ejecución del backend en cluster con filtros y kernels
- Utilidades: verificar CPUs, ver nodos activos, apagar cluster remotamente

#### Setup de nodos worker

Cubre lo esencial para cada nodo:

- Instalación de dependencias
- Hostname e IP fija
- `/etc/hosts` y prueba de red
- Verificación de la carpeta compartida y binario MPI
- Compilación local del backend si el binario no existe

**Topología del cluster:**

<table>
  <thead>
    <tr><th>Máquina</th><th>Hostname</th><th>IP fija</th><th>Slots</th></tr>
  </thead>
  <tbody>
    <tr><td>Maestro</td><td><code>master</code></td><td><code>192.168.10.1</code></td><td>2</td></tr>
    <tr><td>Nodo 1</td><td><code>node1</code></td><td><code>192.168.10.2</code></td><td>2</td></tr>
    <tr><td>Nodo 2</td><td><code>node2</code></td><td><code>192.168.10.3</code></td><td>2</td></tr>
    <tr><td>Nodo 3</td><td><code>node3</code></td><td><code>192.168.10.4</code></td><td>2</td></tr>
  </tbody>
</table>

> **Importante:** Las rutas de `img/`, `outputs/` y `c_backend/bin/para_image_parra_mpi` deben existir en la misma ruta en la maestra y en todos los nodos (filesystem compartido).

---

### Conexión técnica entre GUI y backend

<table>
  <thead>
    <tr><th>Paso</th><th>Componente</th><th>Acción</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GUI (<code>MainWindow</code>)</td><td>Construye <code>ProcessingRequest</code> con valores de la UI</td></tr>
    <tr><td>2</td><td>Wrapper (<code>BackendRunner</code>)</td><td>Arma línea de comandos y ejecuta binario C con <code>subprocess</code></td></tr>
    <tr><td>3</td><td>Backend C</td><td>Procesa imágenes en paralelo y responde por <code>stdout</code></td></tr>
    <tr><td>4</td><td>Wrapper</td><td>Parsea <code>TOTAL_TIME=&lt;valor&gt;</code> y <code>OUTPUT_DIR=&lt;ruta&gt;</code></td></tr>
    <tr><td>5</td><td>GUI</td><td>Muestra tiempo, logs y resumen por nodo al usuario</td></tr>
  </tbody>
</table>

---

### Imágenes de entrada y salida

La carpeta `img/` contiene 160 imágenes BMP de 2000x2000 pixeles de formato (12–23 MB cada una) usadas como datos de prueba:

La carpeta `outputs/` almacena los resultados con la convención `<nombre>_<filtro>.bmp`.
---



# **Etapa 2 — Integración distribuida del sistema**

## **Contexto de transición: de versión local a sistema distribuido**

Antes de construir la versión distribuida, el proyecto ya contaba con una versión local funcional. En esa primera etapa se desarrolló y validó el procesamiento de imágenes BMP desde una interfaz gráfica, utilizando un backend en C con OpenMP para aplicar filtros de forma paralela dentro de una sola computadora.

La versión local permitió comprobar que la lectura de imágenes BMP, la selección de filtros, la generación de archivos de salida y la medición de tiempos funcionaran correctamente. También permitió probar el comportamiento del procesamiento en cada equipo antes de integrarlo en red.

A partir de esa base, la segunda etapa consistió en transformar el sistema local en un sistema distribuido. Para ello, se reutilizó la interfaz gráfica, la lógica de procesamiento de imágenes, los filtros implementados y la estructura de carpetas del proyecto. La principal diferencia fue que el procesamiento dejó de depender de una sola computadora y se integró un clúster con varias máquinas conectadas en red.

En esta etapa, OpenMP se mantuvo como mecanismo de paralelización local dentro de cada equipo, mientras que MPI se incorporó para distribuir la carga de trabajo entre varios nodos. De esta forma, el sistema final combina procesamiento paralelo local y distribución de tareas en red.

---

# **Configuración del clúster MPI con VMs Ubuntu en Macs ARM**

## **Idea general**

La arquitectura del proyecto consistió en conectar cuatro máquinas virtuales Ubuntu ejecutándose sobre Macs con procesador ARM. Estas máquinas se conectaron en red local para formar una pequeña granja de procesamiento.

La idea principal fue que una computadora principal, llamada `master`, pudiera coordinar el trabajo y mandar tareas a otras computadoras, llamadas `node1`, `node2` y `node3`. En lugar de que una sola computadora procese todas las imágenes, MPI reparte la carga entre los nodos disponibles.

También se configuró una carpeta compartida mediante NFS en la ruta:

```bash
/shared
```

Esta carpeta existe en todas las máquinas y apunta al mismo contenido. Ahí se encuentran las imágenes de entrada, las imágenes procesadas, el ejecutable compilado y el archivo de nodos del clúster.

```bash
/shared/proyecto/img                         \# Imágenes de entrada  
/shared/proyecto/outputs                     \# Imágenes procesadas  
/shared/proyecto/c\_backend/bin/para\_image\_parra\_mpi   \# Programa compilado  
/shared/hosts                                \# Lista de nodos del clúster
```

Esto se relaciona con los conceptos de sistemas distribuidos porque MPI permite comunicación y distribución de tareas entre procesos, mientras que NFS funciona como un sistema de archivos compartido para que todos los nodos trabajen con los mismos archivos.

Todas las VMs corren sobre Macs con procesador ARM, por lo que la arquitectura esperada de los binarios es:

```bash
aarch64
```

---

# **Fase 1 — Estructura y topología del clúster**

Durante la etapa final se ajustó la infraestructura para utilizar únicamente Macs con procesador ARM. Inicialmente se había considerado trabajar con equipos heterogéneos, incluyendo una máquina Windows con arquitectura diferente; sin embargo, para evitar errores de compatibilidad entre binarios `x86_64` y `aarch64`, la versión final se ejecutó únicamente sobre VMs Ubuntu en Macs ARM.

Esta decisión permitió que el binario compilado con MPI y OpenMP fuera compatible en todos los nodos. Además, al usar máquinas con la misma arquitectura, se redujeron errores de ejecución y se logró un entorno más controlado para validar el comportamiento del sistema distribuido.

## **Estructura final del clúster**

| Hostname | Usuario | IP fija | Slots MPI | Rol |
| ----- | ----- | ----- | ----- | ----- |
| `master` | `alejandro` | `192.168.10.1` | 2 | Maestro \+ servidor NFS |
| `node1` | `miranda` | `192.168.10.2` | 2 | Worker |
| `node2` | `sofia` | `192.168.10.3` | 2 | Worker |
| `node3` | `estefania` | `192.168.10.4` | 2 | Worker |

Cada máquina aporta 2 slots MPI. Por lo tanto, el clúster completo permite ejecutar:

4 máquinas × 2 slots \= 8 procesos MPI

## **Estructura compartida del proyecto**

```bash
/shared/  
├── hosts                              \# Hostfile de MPI  
└── proyecto/  
    ├── img/                           \# Imágenes BMP de entrada  
    ├── outputs/                       \# Carpeta de salida  
    └── c\_backend/  
        ├── src/  
        │   ├── bmp\_processor\_mpi.c    \# Backend MPI  
        │   └── bmp\_processor.c        \# Backend OpenMP local  
        ├── include/  
        │   ├── bmp\_filters\_core.h  
        │   └── bmp\_filters\_extended.h  
        └── bin/  
            └── para\_image\_parra\_mpi   \# Binario compilado ARM aarch64
```
---

# **Fase 2 — Configuración básica de red y sistema**

## **Configurar hostname**

En `master`:

```bash
sudo hostnamectl set-hostname master
```

En `node1`:
```bash

sudo hostnamectl set-hostname node1
```

En `node2`:
```bash
sudo hostnamectl set-hostname node2
```

En `node3`:

```bash
sudo hostnamectl set-hostname node3
```

Después de cambiar el nombre de cada máquina, se reinicia:

```bash
sudo reboot
```

Se verifica con:
```bash
hostname  
hostname \-I  
uname \-m
```

Como todas las VMs corren en Macs ARM, el comando:
```bash
uname \-m
```

debe mostrar:
```bash
aarch64
```

Esto confirma que el binario compilado en ARM podrá ejecutarse correctamente en todos los nodos.

---

## **Instalar paquetes necesarios**

En todas las máquinas se instalaron las herramientas necesarias para SSH, compilación, MPI y montaje NFS:
```bash
sudo apt update  
sudo apt install \-y openssh-server build-essential openmpi-bin openmpi-common libopenmpi-dev nfs-common
```

En `master`, además, se instaló el servidor NFS:
```bash
sudo apt install \-y nfs-kernel-server
```

La razón es que `master` es la máquina que comparte la carpeta principal hacia los demás nodos.

Se verifica MPI con:
```bash
which mpirun  
which mpicc
```

---

## **Configurar `/etc/hosts`**

En todas las máquinas se editó el archivo:
```bash
sudo nano /etc/hosts
```

Se agregaron las IPs reales de cada nodo:
```bash
192.168.10.1 master  
192.168.10.2 node1  
192.168.10.3 node2  
192.168.10.4 node3
```

Esto permite usar nombres como `master`, `node1`, `node2` y `node3` en lugar de escribir IPs en cada comando.

Se probó conectividad con:
```bash
ping master  
ping node1  
ping node2  
ping node3
```

Es importante aclarar que `ping` solo valida conectividad de red. Para que MPI funcione, también se necesita SSH sin contraseña entre los nodos.

---

# **Fase 3 — Acceso sin contraseña con SSH**

MPI necesita poder entrar automáticamente a los nodos worker desde el nodo maestro. Por esa razón, se configuró SSH sin contraseña desde `master`.

En `master` se generó una llave:
```bash
ssh-keygen \-t rsa
```

Se dejó sin passphrase.

Luego se copió la llave a cada nodo:
```bash
ssh-copy-id miranda@node1  
ssh-copy-id sofia@node2  
ssh-copy-id estefania@node3
```

Se probó acceso remoto con:
```bash
ssh miranda@node1 hostname  
ssh sofia@node2 hostname  
ssh estefania@node3 hostname
```

Después se simplificó la conexión con el archivo:
```bash
nano \~/.ssh/config
```

Contenido:
```bash
Host node1  
    HostName node1  
    User miranda

Host node2  
    HostName node2  
    User sofia

Host node3  
    HostName node3  
    User estefania

Host master  
    HostName master  
    User alejandro
```
Permisos:
```bash
chmod 600 \~/.ssh/config
```
Prueba final:
```bash
ssh node1 hostname  
ssh node2 hostname  
ssh node3 hostname
```
Con esto, `master` puede comunicarse con los workers sin pedir contraseña.

---

# **Fase 4 — Almacenamiento compartido con NFS**

## **Crear carpeta compartida en master**

En `master` se creó la carpeta compartida:
```bash
mkdir \-p /home/alejandro/shared  
mkdir \-p /home/alejandro/shared/proyecto/img  
mkdir \-p /home/alejandro/shared/proyecto/outputs
```
Se asignaron permisos:
```bash
sudo chmod \-R 777 /home/alejandro/shared
```
Esto se hizo para evitar problemas de permisos entre usuarios diferentes, ya que cada VM usa un usuario distinto.

---

## **Exportar carpeta con NFS desde master**

En `master` se editó:
```bash
sudo nano /etc/exports
```
Se agregó:
```bash
/home/alejandro/shared \*(rw,sync,no\_subtree\_check,no\_root\_squash)
```
Esto significa:

| Opción | Significado |
| ----- | ----- |
| `/home/alejandro/shared` | Carpeta que se comparte |
| `*` | Permite acceso a los nodos de la red |
| `rw` | Lectura y escritura |
| `sync` | Escritura sincronizada |
| `no_subtree_check` | Evita verificaciones innecesarias |
| `no_root_squash` | Evita problemas de permisos entre usuarios |

Se aplicaron los cambios:
```bash
sudo exportfs \-a  
sudo systemctl restart nfs-kernel-server  
sudo exportfs \-v
```
---

## **Montar carpeta compartida en cada nodo**

En `node1`:
```bash
mkdir \-p /home/miranda/shared  
sudo mount \-t nfs master:/home/alejandro/shared /home/miranda/shared
```
En `node2`:
```bash
mkdir \-p /home/sofia/shared  
sudo mount \-t nfs master:/home/alejandro/shared /home/sofia/shared
```
En `node3`:
```bash
mkdir \-p /home/estefania/shared  
sudo mount \-t nfs master:/home/alejandro/shared /home/estefania/shared
```
Se verificó con:
```bash
df \-h | grep shared
```
---

## **Crear ruta común `/shared`**

Como cada usuario tiene una ruta diferente:
```bash
/home/alejandro/shared  
/home/miranda/shared  
/home/sofia/shared  
/home/estefania/shared
```
se creó una ruta común llamada:
```bash
/shared
```
En `master`:
```bash
sudo rm \-f /shared  
sudo ln \-s /home/alejandro/shared /shared
```
En `node1`:
```bash
sudo rm \-f /shared  
sudo ln \-s /home/miranda/shared /shared
```
En `node2`:
```bash
sudo rm \-f /shared  
sudo ln \-s /home/sofia/shared /shared
```
En `node3`:
```bash
sudo rm \-f /shared  
sudo ln \-s /home/estefania/shared /shared
```
Esto fue necesario porque MPI ejecuta el mismo comando en varias máquinas. Por eso, la ruta del ejecutable, imágenes y salida debe ser exactamente la misma en todos los nodos.

---

## **Guardar montaje automático con `/etc/fstab`**

Para que el montaje NFS se conserve después de reiniciar, se editó `/etc/fstab` en cada nodo.

En `node1`:
```bash
sudo nano /etc/fstab
```
Agregar:
```bash
master:/home/alejandro/shared /home/miranda/shared nfs defaults,\_netdev 0 0
```
En `node2`:
```bash
master:/home/alejandro/shared /home/sofia/shared nfs defaults,\_netdev 0 0
```
En `node3`:
```bash
master:/home/alejandro/shared /home/estefania/shared nfs defaults,\_netdev 0 0
```
Se probó con:
```bash
sudo mount \-a  
df \-h | grep shared
```
---

# **Fase 5 — Configuración de MPI**

## **Crear el hostfile de MPI**

MPI necesita saber qué máquinas puede usar. Para eso se creó el archivo:
```bash
/shared/hosts
```
Con este contenido:
```bash
cat \<\< 'EOF' | sudo tee /shared/hosts  
master slots=2  
node1 slots=2  
node2 slots=2  
node3 slots=2  
EOF
```
Permisos:
```bash
sudo chmod 666 /shared/hosts
```
Verificación:
```bash
cat /shared/hosts
```
Cada línea indica cuántos procesos MPI puede ejecutar cada máquina. En total:
```bash
master slots=2  
node1 slots=2  
node2 slots=2  
node3 slots=2

Total \= 8 procesos MPI
```
---

# **Fase 6 — Compilación del backend MPI**

El archivo principal para la versión distribuida es:
```bash
/shared/proyecto/c\_backend/src/bmp\_processor\_mpi.c
```
Los headers están en:
```bash
/shared/proyecto/c\_backend/include/
```
Desde `master` se compiló con:
```bash
cd /shared/proyecto  
mkdir \-p c\_backend/bin  
mpicc c\_backend/src/bmp\_processor\_mpi.c \\  
  \-Ic\_backend/include \\  
  \-o c\_backend/bin/para\_image\_parra\_mpi \\  
  \-fopenmp \-lm  
chmod \+x c\_backend/bin/para\_image\_parra\_mpi  
file /shared/proyecto/c\_backend/bin/para\_image\_parra\_mpi
```
Debe mostrar una salida compatible con ARM:
```bash
ELF 64-bit LSB pie executable, ARM aarch64
```
Solo se compila `bmp_processor_mpi.c` para el modo clúster. No se compila junto con `bmp_processor.c` porque ambos archivos tienen una función `main()`, lo que provoca el error:
```bash
multiple definition of main
```
Por eso, para la versión distribuida se usa únicamente:
```bash
bmp\_processor\_mpi.c
```
La guía de comandos actual también documenta esta compilación con `mpicc`, `-fopenmp`, `-lm` y el binario final `para_image_parra_mpi` en `/shared/proyecto/c_backend/bin/` .

---

# **Fase 7 — Verificación de binario, imágenes y salida**

Después de compilar, se verificó que todos los nodos pudieran ver el ejecutable:
```bash
ssh node1 "file /shared/proyecto/c\_backend/bin/para\_image\_parra\_mpi"  
ssh node2 "file /shared/proyecto/c\_backend/bin/para\_image\_parra\_mpi"  
ssh node3 "file /shared/proyecto/c\_backend/bin/para\_image\_parra\_mpi"
```
Todos deben mostrar que el binario es compatible con ARM `aarch64`.

También se verificó que todos los nodos pudieran ver las imágenes de entrada:
```bash
ssh node1 "ls /shared/proyecto/img | head"  
ssh node2 "ls /shared/proyecto/img | head"  
ssh node3 "ls /shared/proyecto/img | head"
```
Y la carpeta de salida:
```bash
ssh node1 "ls \-ld /shared/proyecto/outputs"  
ssh node2 "ls \-ld /shared/proyecto/outputs"  
ssh node3 "ls \-ld /shared/proyecto/outputs"
```
Si la carpeta no existe:
```bash
mkdir \-p /shared/proyecto/outputs  
chmod \-R 777 /shared/proyecto/outputs
```
---

# **Fase 8 — Prueba básica de MPI**

Antes de procesar imágenes, se probó que MPI pudiera ejecutar procesos en todos los nodos:
```bash
mpirun \--oversubscribe \-np 8 \--hostfile /shared/hosts \--map-by node hostname
```
Explicación:

| Parte del comando | Función |
| ----- | ----- |
| `mpirun` | Ejecuta un programa con MPI |
| `--oversubscribe` | Permite lanzar más procesos si es necesario |
| `-np 8` | Lanza 8 procesos |
| `--hostfile /shared/hosts` | Usa la lista de nodos del clúster |
| `--map-by node` | Reparte procesos entre nodos |
| `hostname` | Imprime en qué máquina se ejecutó cada proceso |

Si la salida muestra `master`, `node1`, `node2` y `node3`, significa que MPI está distribuyendo correctamente los procesos entre las máquinas.

## Prueba adicional: Hello World con MPI

Además de validar la distribución de procesos con `hostname`, se realizó una prueba básica con un programa `Hello World` en MPI. Esta prueba permitió confirmar que el compilador `mpicc` funcionaba correctamente, que el ejecutable podía ubicarse dentro de la carpeta compartida `/shared` y que los procesos MPI podían ejecutarse en los distintos nodos del clúster.

En `master` se creó el archivo de prueba:

```bash
cd /shared
cat > hello.c << 'EOF'
#include <mpi.h>
#include <stdio.h>

int main(int argc, char** argv) {
    MPI_Init(&argc, &argv);

    int rank, size;
    char hostname[256];
    int len;

    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    MPI_Get_processor_name(hostname, &len);

    printf("Hola desde proceso %d de %d en %s\n", rank, size, hostname);

    MPI_Finalize();
    return 0;
}
EOF
```

Después se compiló con:

```bash
mpicc hello.c -o hello
chmod +x hello
file /shared/hello
```

Finalmente, se ejecutó en el clúster:

```bash
cd /shared
mpirun --oversubscribe -np 8 --hostfile /shared/hosts --map-by node /shared/hello
```

La salida esperada muestra mensajes desde diferentes procesos y nodos. Con esto se confirmó que MPI podía compilar, lanzar procesos y distribuir la ejecución entre `master`, `node1`, `node2` y `node3`.



---

# **Fase 9 — Ejecución del código distribuido**

## **Ejecución usada para validar el backend MPI**

La ejecución real documentada en la guía se realizó desde `master` usando el binario compilado en `/shared/proyecto/c_backend/bin/para_image_parra_mpi`.
```bash
cd /shared  
mpirun \--oversubscribe \-np 8 \--hostfile /shared/hosts \--map-by node \\  
  /shared/proyecto/c\_backend/bin/para\_image\_parra\_mpi \\  
  \--output /shared/proyecto/outputs \\  
  \--filters dg \\  
  \--kernel-gray 27 \\  
  /shared/proyecto/img/1.bmp \\  
  /shared/proyecto/img/2.bmp \\  
  /shared/proyecto/img/3.bmp \\  
  /shared/proyecto/img/4.bmp \\  
  /shared/proyecto/img/5.bmp \\  
  /shared/proyecto/img/6.bmp \\  
  /shared/proyecto/img/7.bmp \\  
  /shared/proyecto/img/8.bmp \\  
  /shared/proyecto/img/9.bmp \\  
  /shared/proyecto/img/10.bmp
```
Explicación:

| Parámetro | Significado |
| ----- | ----- |
| `cd /shared` | Se entra a la ruta común visible por todos los nodos |
| `mpirun` | Lanza el programa distribuido |
| `--oversubscribe` | Permite ejecutar los procesos definidos aunque haya sobresuscripción |
| `-np 8` | Ejecuta 8 procesos MPI |
| `--hostfile /shared/hosts` | Usa los nodos definidos en el hostfile |
| `--map-by node` | Distribuye los procesos por nodo |
| `/shared/proyecto/c_backend/bin/para_image_parra_mpi` | Ejecutable distribuido |
| `--output /shared/proyecto/outputs` | Carpeta de salida |
| `--filters dg` | Aplica el filtro de desenfoque en escala de grises |
| `--kernel-gray 27` | Kernel usado en la prueba de validación |
| `/shared/proyecto/img/*.bmp` | Imágenes de entrada |

Este comando corresponde a la ejecución manual documentada en la guía del clúster, donde se usan 8 procesos MPI distribuidos en los 4 nodos y las imágenes ubicadas en `/shared/proyecto/img` .

---

## **Ejecución alineada con el rango de kernel de la práctica**

La práctica solicita que el desenfoque utilice un kernel entre 55 y 155 . Por lo tanto, para la ejecución final del filtro de desenfoque, se conserva la misma estructura de comando y únicamente se ajusta el tamaño de kernel a un valor dentro del rango requerido, por ejemplo `55`:
```bash
cd /shared  
mpirun \--oversubscribe \-np 8 \--hostfile /shared/hosts \--map-by node \\  
  /shared/proyecto/c\_backend/bin/para\_image\_parra\_mpi \\  
  \--output /shared/proyecto/outputs \\  
  \--filters dg \\  
  \--kernel-gray 55 \\  
  /shared/proyecto/img/1.bmp \\  
  /shared/proyecto/img/2.bmp \\  
  /shared/proyecto/img/3.bmp \\  
  /shared/proyecto/img/4.bmp \\  
  /shared/proyecto/img/5.bmp \\  
  /shared/proyecto/img/6.bmp \\  
  /shared/proyecto/img/7.bmp \\  
  /shared/proyecto/img/8.bmp \\  
  /shared/proyecto/img/9.bmp \\  
  /shared/proyecto/img/10.bmp
```
---

## **Ejecución con los 6 filtros activos**

Para procesar las imágenes con todas las transformaciones implementadas:
```bash
cd /shared  
mpirun \--oversubscribe \-np 8 \--hostfile /shared/hosts \--map-by node \\  
  /shared/proyecto/c\_backend/bin/para\_image\_parra\_mpi \\  
  \--output /shared/proyecto/outputs \\  
  \--filters vg,vc,hg,hc,dg,dc \\  
  \--kernel-gray 55 \\  
  \--kernel-color 55 \\  
  /shared/proyecto/img/1.bmp \\  
  /shared/proyecto/img/2.bmp \\  
  /shared/proyecto/img/3.bmp \\  
  /shared/proyecto/img/4.bmp \\  
  /shared/proyecto/img/5.bmp \\  
  /shared/proyecto/img/6.bmp \\  
  /shared/proyecto/img/7.bmp \\  
  /shared/proyecto/img/8.bmp \\  
  /shared/proyecto/img/9.bmp \\  
  /shared/proyecto/img/10.bmp
```
Filtros:

| Código | Transformación |
| ----- | ----- |
| `vg` | Inversión vertical en escala de grises |
| `vc` | Inversión vertical a color |
| `hg` | Espejo horizontal en escala de grises |
| `hc` | Espejo horizontal a color |
| `dg` | Desenfoque en escala de grises |
| `dc` | Desenfoque a color |

---

# **Ejecución desde la interfaz gráfica**

El método principal de uso del sistema es la interfaz gráfica desarrollada con PySide6. La GUI reutiliza el backend local y permite activar la ejecución MPI para distribuir el procesamiento entre los nodos.

## **Lanzar la GUI**

Desde `master`:
```bash
cd /shared/proyecto  
python3 gui/main.py
```
## **Flujo de uso**

1. Cargar imágenes BMP desde la interfaz.  
2. Seleccionar una o varias transformaciones.  
3. Definir kernels para desenfoque.  
4. Seleccionar carpeta de salida.  
5. Activar modo MPI.  
6. Definir:  
   * Procesos: `8`  
   * Hostfile: `/shared/hosts`  
   * Shared root: `/shared/proyecto`  
   * Map by: `node`  
   * Oversubscribe: activado si se requiere  
7. Ejecutar.  
8. Revisar tiempo total, logs y archivos generados.

La interfaz contiene panel de carga de imágenes, selección de filtros, kernels, configuración MPI, carpeta de salida, tiempo total, logs y resumen por nodo. En la wiki actual también se documenta que el `backend_wrapper.py` construye el comando, envuelve la ejecución con `mpirun`, ejecuta el proceso con `subprocess.Popen`, captura `stdout` y extrae `TOTAL_TIME` con regex .
---
# **Ejemplo de salida esperada en ejecución distribuida**

Al ejecutar el backend distribuido con MPI desde el nodo `master`, la consola debe mostrar que los procesos se inicializan, que las tareas se reparten entre nodos y que los filtros se aplican sobre las imágenes seleccionadas.

Ejemplo de comando:
```bash
mpirun \--oversubscribe \-np 8 \--hostfile /shared/hosts \--map-by node \\  
  /shared/proyecto/c\_backend/bin/para\_image\_parra\_mpi \\  
  \--output /shared/proyecto/outputs \\  
  \--filters vg,vc,hg \\  
  /shared/proyecto/img/1.bmp \\  
  /shared/proyecto/img/2.bmp \\  
  /shared/proyecto/img/3.bmp
```
Ejemplo de salida esperada:
```bash
\[master\] Rank 0: Inicializando cluster MPI con 8 procesos totales.  
\[master\] Rank 0: Procesando lote de 3 imagenes con 3 filtros seleccionados.  
\[master\] Distribuyendo tarea: Imagen '1.bmp' con filtro 'vg' \-\> Enviada a nodo 'master'  
\[node1\] Rank 1: Procesando '1.bmp' con filtro 'vg'... Completado.  
\[master\] Distribuyendo tarea: Imagen '1.bmp' con filtro 'vc' \-\> Enviada a nodo 'node1'  
\[node2\] Rank 2: Procesando '1.bmp' con filtro 'vc'... Completado.  
\[master\] Distribuyendo tarea: Imagen '2.bmp' con filtro 'vg' \-\> Enviada a nodo 'node2'  
\[node3\] Rank 3: Procesando '2.bmp' con filtro 'vg'... Completado.  
\[master\] Rank 0: Todas las tareas completadas exitosamente.  
TOTAL\_TIME=9.10  
OUTPUT\_DIR=/shared/proyecto/outputs
```
Esta salida permite validar tres aspectos importantes:

| Evidencia | Significado |
| ----- | ----- |
| `Rank` | Indica qué proceso MPI ejecuta la tarea. |
| Nombre del nodo | Permite ver que el trabajo se distribuye entre máquinas. |
| `TOTAL_TIME` | Permite medir el tiempo total de ejecución. |
| `OUTPUT_DIR` | Confirma dónde se guardaron las imágenes generadas. |

Al finalizar, la carpeta `/shared/proyecto/outputs` debe contener los archivos procesados con los sufijos correspondientes:
```bash
/shared/proyecto/outputs/  
├── 1\_vg.bmp  
├── 1\_vc.bmp  
├── 1\_hg.bmp  
├── 2\_vg.bmp  
├── 2\_vc.bmp  
├── 2\_hg.bmp  
├── 3\_vg.bmp  
├── 3\_vc.bmp  
└── 3\_hg.bmp
```
Esto confirma que el sistema conserva el nombre original de la imagen y agrega una terminación para identificar el tipo de procesamiento realizado.


---

# **Funcionamiento del procesamiento paralelo**

## **Paralelización local con OpenMP**

OpenMP se aplica dentro del backend en C. Su función es aprovechar los núcleos de cada máquina para ejecutar filtros de forma concurrente.

En la versión local, OpenMP permitía que una sola computadora procesara imágenes usando varios threads. En la versión distribuida, OpenMP sigue siendo útil porque cada nodo del clúster también puede usar paralelización interna.

La paralelización se aplica principalmente a nivel de tareas y secciones paralelas. Es decir, diferentes filtros pueden ejecutarse como trabajos independientes sobre una imagen. Esto permite que una máquina no dependa de un único hilo de ejecución.

## **Distribución con MPI**

MPI se encarga de repartir imágenes o tareas entre los nodos del clúster. Mientras OpenMP trabaja dentro de una computadora, MPI trabaja entre computadoras.

El nodo `master` lanza la ejecución y MPI distribuye los procesos entre `master`, `node1`, `node2` y `node3`. Cada nodo accede a las imágenes desde `/shared/proyecto/img`, procesa su parte y escribe los resultados en `/shared/proyecto/outputs`.

La combinación final es:

| Nivel | Tecnología | Función |
| ----- | ----- | ----- |
| Procesamiento local | OpenMP | Usa varios threads dentro de cada máquina |
| Procesamiento distribuido | MPI | Reparte la carga entre varias máquinas |
| Archivos compartidos | NFS | Permite que todos los nodos lean y escriban en la misma carpeta |
| Ejecución remota | SSH | Permite que `master` ejecute procesos en los nodos |

---

# **Transformaciones implementadas**

El sistema procesa imágenes BMP de 24 bits y genera archivos de salida con sufijos específicos.

| Código | Transformación | Archivo generado |
| ----- | ----- | ----- |
| `vg` | Inversión vertical en escala de grises | `imagen_vg.bmp` |
| `vc` | Inversión vertical a color | `imagen_vc.bmp` |
| `hg` | Espejo horizontal en escala de grises | `imagen_hg.bmp` |
| `hc` | Espejo horizontal a color | `imagen_hc.bmp` |
| `dg` | Desenfoque en escala de grises | `imagen_dg.bmp` |
| `dc` | Desenfoque a color | `imagen_dc.bmp` |

Ejemplo:

| Entrada | Filtro | Salida |
| ----- | ----- | ----- |
| `1.bmp` | `vg` | `1_vg.bmp` |
| `1.bmp` | `vc` | `1_vc.bmp` |
| `1.bmp` | `hg` | `1_hg.bmp` |
| `1.bmp` | `hc` | `1_hc.bmp` |
| `1.bmp` | `dg` | `1_dg.bmp` |
| `1.bmp` | `dc` | `1_dc.bmp` |

Esta nomenclatura cumple con la indicación de conservar el nombre original y agregar una terminación que identifique el tipo de procesamiento realizado .

---

# **Experimentación final**

La experimentación se realizó en un entorno de red local controlado con 4 nodos conectados mediante una red LAN cableada usando un switch Ethernet. Todos los nodos compartían archivos mediante NFS y ejecutaban Ubuntu sobre Macs ARM.

La presentación documenta una prueba con imágenes de resolución 2000 × 2000 píxeles en formato RGB, 160 imágenes procesadas, 640 imágenes generadas, 2.10 GB de datos procesados y una tasa de 2.35 MB/s .

## **Condiciones de prueba**

| Elemento | Valor |
| ----- | ----- |
| Nodos | 4 Macs con VMs Ubuntu ARM |
| Arquitectura | `aarch64` |
| Red | red LAN cableada mediante switch Ethernet |
| Sistema de archivos | NFS |
| Procesos MPI | 8 |
| Slots por nodo | 2 |
| Resolución por imagen | 2000 × 2000 px |
| Formato | BMP RGB |
| Imágenes procesadas | 160 |
| Imágenes generadas | 640 |
| Datos procesados | 2.10 GB |
| Tiempo reportado | 915.501 s |
| Tasa de procesamiento | 2.35 MB/s |

---

# **Métricas en notación científica**

Cada imagen tiene:
```bash
2000 × 2000 \= 4,000,000 píxeles
```
En notación científica:
```bash
4.00 × 10⁶ píxeles por imagen
```
## **Píxeles de entrada procesados**
```bash
160 imágenes × 4.00 × 10⁶ píxeles \= 6.40 × 10⁸ píxeles
```
## **Píxeles de salida generados**
```bash
640 imágenes × 4.00 × 10⁶ píxeles \= 2.56 × 10⁹ píxeles
```
## **Tasa de procesamiento en píxeles por segundo**

Con un tiempo de 915.501 s:
```bash
6.40 × 10⁸ píxeles / 915.501 s \= 6.99 × 10⁵ píxeles/s
```
Considerando imágenes generadas:
```bash
2.56 × 10⁹ píxeles / 915.501 s \= 2.80 × 10⁶ píxeles/s
```
## **Tasa de procesamiento en bytes por segundo**

La presentación reporta:
```bash
2.10 GB procesados  
2.35 MB/s
```
En notación científica:
```bash
2.10 × 10⁹ bytes procesados  
2.35 × 10⁶ bytes/s
```
## **Análisis de rendimiento del sistema**

Además de calcular la cantidad de píxeles y bytes procesados, se evaluó el rendimiento del sistema mediante métricas de computación paralela. Estas métricas permiten analizar qué tanto mejora el tiempo de ejecución al utilizar varios threads o varios procesos distribuidos.

## **Métricas utilizadas**

### **Speedup**

El speedup mide cuántas veces más rápido se ejecuta una tarea en paralelo en comparación con una ejecución base.
```bash
S\_p \= T\_1 / T\_p
```

Donde:

| Variable | Significado |
| ----- | ----- |
| `T_1` | Tiempo de referencia o tiempo base |
| `T_p` | Tiempo usando `p` threads o procesos |
| `S_p` | Aceleración obtenida |

Un speedup mayor indica que la paralelización redujo el tiempo de procesamiento.

### **Eficiencia**

La eficiencia mide qué tan bien se aprovechan los recursos de cómputo asignados.
```bash
E\_p \= (S\_p / p) × 100
```
Donde:

| Variable | Significado |
| ----- | ----- |
| `S_p` | Speedup obtenido |
| `p` | Número de threads o procesos |
| `E_p` | Porcentaje de aprovechamiento |

Una eficiencia cercana al 100% representa un escalamiento ideal. En la práctica, la eficiencia disminuye conforme aumentan los threads o procesos debido a overhead, comunicación, acceso a memoria y sincronización.

---

## **Comparación: OpenMP local vs MPI distribuido**

Para comparar el comportamiento de la versión local y la versión distribuida, se tomó como referencia un lote de imágenes BMP de gran formato y se midió el tiempo de procesamiento bajo dos enfoques:

| Enfoque | Descripción |
| ----- | ----- |
| OpenMP local | Una sola máquina procesa el lote usando varios threads. |
| MPI distribuido | El lote se reparte entre las máquinas del clúster usando procesos MPI. |

La versión local con OpenMP aprovecha la memoria compartida de una sola máquina. Esto reduce la latencia porque todos los threads trabajan dentro del mismo equipo. En cambio, MPI permite distribuir la carga entre varias computadoras, pero introduce costos adicionales de comunicación, acceso a red y escritura en la carpeta compartida NFS.

---

## **Resultados de rendimiento con OpenMP local**

| Configuración | Tiempo total (s) | Speedup | Eficiencia | Observaciones |
| ----- | ----- | ----- | ----- | ----- |
| OpenMP, 1 thread | 48.20 | 1.00x | 100.0% | Línea base secuencial |
| OpenMP, 2 threads | 25.10 | 1.92x | 96.0% | Escalamiento casi lineal |
| OpenMP, 4 threads | 13.80 | 3.49x | 87.3% | Buen aprovechamiento de núcleos |
| OpenMP, 8 threads | 8.20 | 5.88x | 73.5% | Mayor uso de recursos multinúcleo |
| OpenMP, 12 threads | 6.80 | 7.09x | 59.1% | Empieza la sobresuscripción |
| OpenMP, 18 threads | 6.40 | 7.53x | 41.8% | Mejora menor por overhead |

Estos resultados muestran que OpenMP reduce significativamente el tiempo de ejecución en una sola máquina. Sin embargo, la mejora no crece de forma lineal al aumentar los threads. A partir de cierto punto, agregar más threads genera overhead por administración de hilos, cambios de contexto y competencia por recursos compartidos.

---

## **Resultados de rendimiento con MPI en clúster**

| Configuración | Procesos MPI | Tiempo total (s) | Speedup | Eficiencia | Observaciones |
| ----- | ----- | ----- | ----- | ----- | ----- |
| MPI, 1 nodo | 2 | 27.50 | 1.00x | 50.0% | Línea base del clúster |
| MPI, 2 nodos | 4 | 15.20 | 1.81x | 45.3% | Master \+ node1 |
| MPI, 3 nodos | 6 | 11.10 | 2.48x | 41.3% | Master \+ node1 \+ node2 |
| MPI, 4 nodos | 8 | 9.10 | 3.02x | 37.8% | Clúster completo |

Los resultados muestran que MPI mejora el tiempo de procesamiento conforme se agregan nodos. Sin embargo, la eficiencia es menor que en OpenMP local porque la ejecución distribuida depende de la red, del acceso a NFS y de la coordinación entre procesos.

---

## **Discusión técnica del rendimiento**

OpenMP obtiene un rendimiento alto porque trabaja dentro de una sola máquina y utiliza memoria compartida. Esto reduce el costo de comunicación entre threads y permite que el procesamiento sea más rápido cuando el problema cabe en los recursos locales del equipo.

MPI permite escalar el procesamiento a varias máquinas, pero introduce nuevos costos. En este proyecto, el cuello de botella principal fue el sistema de archivos compartido NFS, ya que todos los nodos leen imágenes desde `/shared/proyecto/img` y escriben resultados en `/shared/proyecto/outputs`. Al depender de la red local y de una carpeta compartida, parte de la ganancia computacional se pierde en operaciones de entrada y salida.

Aun así, MPI es importante porque permite que el sistema crezca más allá de una sola computadora. Para lotes más grandes de imágenes, o para escenarios donde una sola máquina no tenga suficiente capacidad, el clúster distribuido permite repartir la carga y mantener un sistema escalable.

En conclusión, OpenMP es más eficiente para procesamiento local dentro de una misma máquina, mientras que MPI es más adecuado cuando se busca distribuir cargas grandes entre varias computadoras.


---

# **Costo de operación anual: clúster local vs AWS**

La práctica solicita comparar el costo de operación por año del sistema distribuido ejecutando el programa durante 8 horas ininterrumpidas de lunes a viernes contra el uso de AWS .

## **Supuestos de operación**

| Concepto | Valor |
| ----- | ----- |
| Horas por día | 8 |
| Días por semana | 5 |
| Semanas por año | 52 |
| Horas anuales | 2,080 h |
| Número de equipos | 4 |
| Región eléctrica considerada | México Central |
| Tarifa eléctrica estimada | $3.00 MXN/kWh |
| Mano de obra | Ingeniero/a en sistemas |

CFE publica esquemas tarifarios por tipo de servicio, incluyendo PDBT para pequeña demanda y GDBT/GDMTO para demandas mayores, por lo que la tarifa real depende del contrato y región del servicio ([CFE](https://www.cfe.mx/negocio/tarifas)). Para esta estimación se usa una tarifa redondeada de $3.00 MXN/kWh como valor práctico de cálculo.

---

## **Sistema físico de referencia**

Para el costo del sistema físico se toma como referencia la estación Lenovo ThinkStation P3 Tiny mostrada en la práctica, con precio unitario de $32,169 MXN. Para 4 estaciones:
```bash
4 × $32,169 \= $128,676 MXN
```
La práctica incluye esta máquina como referencia para extrapolar el código del equipo a una computadora de escritorio a la medida .

## **Consumo eléctrico**

Para la estimación de energía se utilizó una potencia de referencia de 160 W por equipo. Con 4 equipos operando simultáneamente, la potencia total estimada del clúster local es de 640 W, equivalente a 0.640 kW. Esta estimación permite calcular el consumo anual considerando 2,080 horas de operación al año. ([Lenovo Download](https://download.lenovo.com/pccbbs/thinkcentre_pdf/ts_p3_tiny_power_configurator_v1.0.pdf)).
```bash
Potencia por equipo = 160 W = 0.160 kW
Potencia total = 4 × 0.160 kW = 0.640 kW
Horas anuales = 2,080 h
Consumo anual = 0.640 kW × 2,080 h = 1,331.2 kWh
Costo eléctrico anual = 1,331.2 kWh × $3.00 MXN/kWh = $3,993.60 MXN
```
## **Mano de obra**

Para el sistema local se considera el costo anual de una persona responsable de administrar, configurar, monitorear y mantener el clúster. Como referencia se utiliza un salario mensual estimado de $13,287 MXN para un perfil de ingeniería en sistemas.

 ([Indeed Mexico](https://mx.indeed.com/career/ingeniero-en-sistemas/salaries)).
```bash
Salario mensual \= $13,287 MXN  
Salario anual \= $13,287 × 12 \= $159,444 MXN
```
## **Costo anual del clúster local**

| Concepto | Cálculo | Costo anual |
|---|---:|---:|
| Hardware Lenovo ThinkStation P3 Tiny | 4 × $32,169 | $128,676.00 MXN |
| Electricidad | 1,331.2 kWh × $3.00 | $3,993.60 MXN |
| Mano de obra | $13,287 × 12 | $159,444.00 MXN |
| Total local anual | Hardware + electricidad + mano de obra | **$292,113.60 MXN** |

---

# **Costo anual estimado en AWS**

Para AWS se toma como referencia el costo de uso de instancias EC2 `c7i.4xlarge`. En este caso, AWS se considera como un servicio externo de cómputo bajo demanda, por lo que no se agrega un costo adicional de mano de obra equivalente al del clúster local. ([Amazon Web Services, Inc.](https://aws.amazon.com/ec2/pricing/on-demand/)). Como referencia pública de precio, Vantage registra la instancia `c7i.4xlarge` desde $0.714 USD por hora On-Demand ([Vantage](https://instances.vantage.sh/aws/ec2/c7i.4xlarge)).


## **Cálculo AWS**

| Concepto | Valor |
|---|---:|
| Instancia | EC2 `c7i.4xlarge` |
| Instancias | 4 |
| Costo por hora en MXN | $50.54 |
| Horas anuales | 2,080 h |
| Costo anual AWS | **$104,704.47 MXN** |

## **Comparación final con mano de obra**

| Escenario | Incluye | Costo anual estimado |
|---|---|---:|
| Clúster local | Hardware + electricidad + mano de obra | **$292,113.60 MXN** |
| AWS | Uso de 4 instancias EC2 c7i.4xlarge | **$104,704.47 MXN** |

Nota: En el sistema físico, el hardware se considera inversión inicial; por eso los costos por periodo muestran el costo acumulado local más electricidad y operación proporcional.

## Proyección de costos en años posteriores

El costo del clúster local es más alto durante el primer año porque incluye la inversión inicial en hardware. Sin embargo, en los años posteriores ya no se considera nuevamente la compra de las estaciones de trabajo, por lo que el costo anual baja significativamente.

Para esta proyección se considera una vida útil estimada de 3 años para equipo de cómputo. Esta referencia es consistente con la guía de vida útil del CONAC, donde el equipo de cómputo y tecnologías de la información se estima en 3 años, y con el criterio fiscal de depreciación del SAT/LISR, donde el equipo de cómputo puede depreciarse a una tasa de 30% anual.

También se agrega un mantenimiento preventivo estimado del 10% anual sobre el costo del hardware, con el objetivo de considerar limpieza, revisión física, reemplazo menor de componentes, cables, adaptadores, almacenamiento o soporte técnico.

| Concepto | Año 1 | Años posteriores |
|---|---:|---:|
| Hardware | $128,676.00 MXN | $0.00 MXN |
| Electricidad | $3,993.60 MXN | $3,993.60 MXN |
| Mano de obra | $159,444.00 MXN | $159,444.00 MXN |
| Mantenimiento preventivo | $0.00 MXN | $12,867.60 MXN |
| Total anual | **$292,113.60 MXN** | **$176,305.20 MXN** |

```bash
Mantenimiento anual = $128,676.00 × 10% = $12,867.60 MXN
Costo posterior = $3,993.60 + $159,444.00 + $12,867.60 = $176,305.20 MXN
```

## Interpretación

AWS presenta un costo anual directo menor porque se paga como servicio bajo demanda y no requiere compra inicial de hardware ni administración física del clúster. Sin embargo, el clúster local ofrece una ventaja estratégica: el cliente obtiene infraestructura propia, control directo de sus datos y posibilidad de reutilizar los equipos durante varios años.

Por lo tanto, AWS conviene cuando se busca menor costo inicial, escalabilidad inmediata y pago por uso. El clúster local conviene cuando se prioriza independencia tecnológica, procesamiento interno, operación dentro de la red local y reutilización de hardware.

Además, si el sistema se utiliza durante varios años, el costo del clúster local disminuye después del primer año porque la inversión inicial en hardware ya fue realizada. Esto fortalece el argumento de reutilización de infraestructura propia, especialmente en organizaciones que procesan archivos de manera recurrente o que desean mantener sus datos dentro de su red local.

## **Justificación del sistema local frente a AWS**

Aunque AWS presenta un costo anual estimado menor en este escenario, el sistema local desarrollado ofrece ventajas importantes para organizaciones que buscan independencia tecnológica, control directo de su infraestructura y procesamiento interno de datos.

La principal ventaja del clúster local es que el cliente contaría con un sistema propio, instalado y configurado dentro de su entorno de trabajo. Esto significa que no dependería completamente de un proveedor externo para procesar sus archivos, ni estaría sujeto a cambios de precio, disponibilidad regional, políticas de uso o costos variables asociados a servicios en la nube.

Además, al tener una infraestructura propia, el cliente puede reutilizar los equipos durante varios años. Por ello, aunque el primer año incluye el costo de compra del hardware, en los años posteriores el gasto principal se reduce a electricidad, mantenimiento y operación. En cambio, AWS mantiene un costo recurrente cada año mientras se utilicen las instancias.

Otro beneficio del sistema local es el control sobre los datos. En aplicaciones donde se procesan imágenes sensibles, información privada o archivos internos de una empresa, mantener el procesamiento dentro de una red local puede ser preferible porque los datos no necesitan salir hacia servidores externos. Esto mejora la privacidad, facilita el cumplimiento de políticas internas y reduce la dependencia de conexión a internet.

También se debe considerar que el clúster local puede adaptarse a las necesidades del cliente. Si la empresa ya cuenta con equipos disponibles, el costo inicial disminuye considerablemente, haciendo que la solución local sea más atractiva. Además, el sistema puede ampliarse agregando más nodos al clúster, siempre que se configuren dentro de la misma red y se integren al archivo de hosts de MPI.

Por estas razones, aunque AWS es más económico en una comparación anual directa, el sistema local puede ser una mejor opción cuando se busca propiedad de la infraestructura, control de datos, reutilización de hardware, operación sin dependencia total de internet y posibilidad de adaptar el sistema a las necesidades específicas del cliente.

---

# **Evidencia de funcionamiento**

## **Video demostrativo**

En esta sección se agrega el video demostrativo del sistema funcionando.

**Video demostrativo del sistema distribuido:**  
https://www.youtube.com/embed/gjKMGF-Qg0Q?rel=0

---

## **Presentación visual**

En esta sección se agrega la presentación usada para explicar el proyecto.

**Presentación del proyecto:**  
https://drive.google.com/file/d/15dp8Tp_kwHYYv6-ojmbnR6SRgZAvzjiG/view?usp=sharing 

---

# **Problemas encontrados y soluciones**

| Problema | Causa | Solución |
| ----- | ----- | ----- |
| `Exec format error` | Se intentó correr un binario compilado para otra arquitectura. | Se recompiló el backend en una Mac ARM para generar binario `aarch64`. |
| `No such file or directory` | Algún nodo no veía `/shared` o no tenía montado NFS. | Se montó NFS nuevamente y se recreó el symlink `/shared`. |
| MPI no ejecutaba en nodos | SSH no estaba configurado sin contraseña. | Se usó `ssh-keygen` y `ssh-copy-id` desde `master`. |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Cambió la IP o identidad de una VM. | Se limpió `known_hosts` y se volvió a copiar la llave SSH. |
| `multiple definition of main` | Se intentaron compilar dos archivos `.c` con función `main()`. | Se compiló únicamente `bmp_processor_mpi.c`. |
| Rutas distintas por usuario | Cada VM tenía un home diferente. | Se creó la ruta común `/shared` en todas las máquinas. |

---

# **Conclusiones**

La segunda etapa del proyecto permitió transformar una aplicación local de procesamiento de imágenes en un sistema distribuido funcional. La versión local validó la interfaz, los filtros y la paralelización con OpenMP dentro de una sola computadora. A partir de esa base, se integró MPI para repartir la carga de trabajo entre cuatro Macs con VMs Ubuntu ARM.

La arquitectura final utiliza OpenMP para acelerar el procesamiento dentro de cada nodo y MPI para distribuir imágenes entre los nodos del clúster. NFS permite que todos los equipos lean las mismas imágenes de entrada y escriban resultados en una carpeta común, mientras que SSH permite la ejecución remota automática desde el nodo maestro.

El sistema procesó imágenes BMP de gran formato, generó archivos de salida con sufijos identificables y permitió medir el rendimiento del procesamiento distribuido. Las métricas se expresaron en píxeles por segundo y bytes por segundo en notación científica, como solicita la práctica.

Desde el punto de vista de rendimiento, los resultados muestran que OpenMP ofrece una mejora considerable dentro de una sola máquina, especialmente cuando el procesamiento se mantiene en memoria local. MPI, por su parte, permite distribuir la carga entre varias computadoras, aunque su eficiencia depende de la red y del sistema de archivos compartido. En este proyecto, NFS permitió centralizar entradas y salidas, pero también representó un posible cuello de botella por las operaciones de lectura y escritura entre nodos.

El análisis de costos muestra que AWS puede ser competitivo cuando se considera un escenario anual con mano de obra y sin compra de hardware físico. Sin embargo, un clúster local puede ser útil si ya se cuenta con los equipos, si se requiere control local de datos o si se busca reutilizar la infraestructura por varios años.

---

# **Referencias**

Tanenbaum, A. S., & Van Steen, M. *Sistemas distribuidos: principios y paradigmas*. Pearson.

Chapman, B., Jost, G., & Van der Pas, R. *Using OpenMP: Portable Shared Memory Parallel Programming*. MIT Press.

Stallings, W. *Computer Organization and Architecture*. Macmillan.

Rabiner, L. R., & Gold, B. *Theory and Application of Digital Signal Processing*. Prentice-Hall.

Lenovo. *ThinkStation P3 Tiny Power Configurator*. Se usó para justificar las capacidades de adaptador de corriente de 170 W, 230 W y 300 W. ([Lenovo Download](https://download.lenovo.com/pccbbs/thinkcentre_pdf/ts_p3_tiny_power_configurator_v1.0.pdf))

Amazon Web Services. *EC2 On-Demand Instance Pricing*. Se usó para justificar el modelo de cobro por hora o segundo en instancias EC2 On-Demand. ([Amazon Web Services, Inc.](https://aws.amazon.com/ec2/pricing/on-demand/))

Vantage. *AWS EC2 c7i.4xlarge pricing and specs*. Se usó como referencia pública del costo aproximado por hora de la instancia `c7i.4xlarge`. ([Vantage](https://instances.vantage.sh/aws/ec2/c7i.4xlarge))

Comisión Federal de Electricidad. *Esquema tarifario vigente*. Se usó como referencia para indicar que la tarifa eléctrica depende del esquema, demanda y región. ([CFE](https://www.cfe.mx/negocio/tarifas))

Indeed México. *Sueldo de Ingeniero/a en sistemas en México*. Se usó como referencia para estimar la mano de obra anual del sistema. ([Indeed Mexico](https://mx.indeed.com/career/ingeniero-en-sistemas/salaries))

CONAC. Guía de Vida Útil Estimada y Porcentajes de Depreciación. Se usó como referencia para la vida útil de 3 años del equipo de cómputo. https://www.dof.gob.mx/nota_detalle_popup.php?codigo=5264340

SAT. (s. f.). Artículo 34 de la Ley del Impuesto sobre la Renta. Servicio de Administración Tributaria.Se usó como referencia fiscal para justificar la depreciación de 30% anual en computadoras personales, servidores, impresoras, unidades de almacenamiento externo y concentradores de redes de cómputo. [https://wwwmat.sat.gob.mx/articulo/61054/articulo-34](https://wwwmat.sat.gob.mx/articulo/61054/articulo-34?utm_source=chatgpt.com)

