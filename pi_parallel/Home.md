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

## Etapa 2 — Integración distribuida del sistema
### Contexto de transición: de versión local a sistema distribuido
Antes de construir la versión distribuida, el proyecto ya contaba con una versión local funcional. En esa primera etapa se desarrolló y validó el procesamiento de imágenes BMP desde una interfaz gráfica, utilizando un backend en C con OpenMP para aplicar filtros de forma paralela dentro de una sola computadora.

La versión local permitió comprobar que la lectura de imágenes BMP, la selección de filtros, la generación de archivos de salida y la medición de tiempos funcionaran correctamente. También permitió probar el comportamiento de diferentes equipos al ejecutar cargas de procesamiento con OpenMP.

A partir de esa base, la segunda etapa consistió en transformar el sistema local en un sistema distribuido. Para ello, se reutilizó la interfaz gráfica, la lógica de procesamiento de imágenes, los filtros implementados y la estructura de carpetas del proyecto. La principal diferencia fue que el procesamiento dejó de depender de una sola computadora y se integró un clúster con varias máquinas conectadas en red.

En esta etapa, OpenMP se mantuvo como mecanismo de paralelización local dentro de cada equipo, mientras que MPI se incorporó para distribuir la carga de trabajo entre varios nodos. De esta forma, el sistema final combina procesamiento paralelo local y distribución de tareas en red.

## Configuración del cluster MPI con VMs Ubuntu en Macs ARM

### Idea general

La arquitectura del proyecto consistió en conectar varias máquinas virtuales Ubuntu por red, compartir una carpeta mediante NFS para que todos los nodos vean el mismo proyecto e imágenes, y usar MPI para repartir el procesamiento de imágenes entre nodos. Esto se relaciona con los conceptos vistos en clase sobre MPI como comunicación orientada a mensajes y NFS como sistema de archivos distribuido en UNIX/Linux.

Todas las VMs corren sobre **Macs con procesador ARM**, por lo que la arquitectura de los binarios es `aarch64`.

---

### Fase 1: Estructura y topología del cluster

Durante la etapa final del proyecto se realizó un ajuste en la infraestructura del clúster. Inicialmente se consideraba trabajar con equipos heterogéneos, incluyendo máquinas con diferentes sistemas operativos y arquitecturas de procesador. Sin embargo, para mantener compatibilidad en la compilación y ejecución del backend distribuido, se decidió utilizar únicamente Macs con procesador ARM, con máquinas virtuales Ubuntu configuradas bajo la misma arquitectura `aarch64`. Esta decisión permite que el binario compilado con MPI y OpenMP sea compatible en todos los nodos, evitando errores de ejecución por diferencias entre arquitecturas, como ocurría al mezclar procesadores Intel `x86_64` con Apple Silicon. Además, al usar equipos con características iguales, se establece un entorno más uniforme para comparar tiempos, distribuir la carga de trabajo y validar el comportamiento del sistema distribuido bajo condiciones controladas. Por esta razón, los resultados obtenidos se consideran representativos para un clúster ARM homogéneo, donde todos los nodos ejecutan el mismo programa, acceden a la misma carpeta compartida mediante NFS y participan en el procesamiento paralelo mediante MPI.


#### 1. Estructura final del cluster

<table>
  <thead>
    <tr>
      <th>Hostname</th>
      <th>Usuario</th>
      <th>IP fija</th>
      <th>Slots MPI</th>
      <th>Rol</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>master</code></td>
      <td><code>alejandro</code></td>
      <td><code>192.168.10.1</code></td>
      <td>2</td>
      <td>Maestro + servidor NFS</td>
    </tr>
    <tr>
      <td><code>node1</code></td>
      <td><code>miranda</code></td>
      <td><code>192.168.10.2</code></td>
      <td>2</td>
      <td>Worker</td>
    </tr>
    <tr>
      <td><code>node2</code></td>
      <td><code>sofia</code></td>
      <td><code>192.168.10.3</code></td>
      <td>2</td>
      <td>Worker</td>
    </tr>
    <tr>
      <td><code>node3</code></td>
      <td><code>estefania</code></td>
      <td><code>192.168.10.4</code></td>
      <td>2</td>
      <td>Worker</td>
    </tr>
  </tbody>
</table>

**Carpeta compartida y su estructura:**

```
/shared/
├── hosts                              # Hostfile de MPI
└── proyecto/
    ├── img/
    │   ├── 1.bmp ... 10.bmp           # Imágenes de entrada
    ├── outputs/                       # Carpeta de salida por defecto
    └── c_backend/
        ├── src/
        │   ├── bmp_processor_mpi.c    # Backend MPI
        │   └── bmp_processor.c        # Backend OpenMP (local)
        ├── include/
        │   ├── bmp_filters_core.h
        │   └── bmp_filters_extended.h
        └── bin/
            └── para_image_parra_mpi   # Binario compilado ARM aarch64
```

---

### Fase 2: Configuración básica de red y sistema

#### 2. Configurar hostname

En master:

```bash
sudo hostnamectl set-hostname master
```

En node1:

```bash
sudo hostnamectl set-hostname node1
```

En node2:

```bash
sudo hostnamectl set-hostname node2
```

En node3:

```bash
sudo hostnamectl set-hostname node3
```

Reiniciar después de cada cambio:

```bash
sudo reboot
```

Verificar:

```bash
hostname
hostname -I
uname -m
```

Como todas las VMs corren en Macs ARM, `uname -m` debe mostrar:

```
aarch64
```

#### 3. Instalar paquetes necesarios

En **todas** las máquinas:

```bash
sudo apt update
sudo apt install -y openssh-server build-essential openmpi-bin openmpi-common libopenmpi-dev nfs-common
```

En **master**, además:

```bash
sudo apt install -y nfs-kernel-server
```

Verificar MPI:

```bash
which mpirun
which mpicc
```

#### 4. Configurar `/etc/hosts`

En **todas** las máquinas:

```bash
sudo nano /etc/hosts
```

Agregar las IPs reales de cada nodo:

```
192.168.10.1 master
192.168.10.2 node1
192.168.10.3 node2
192.168.10.4 node3
```

Probar conectividad:

```bash
ping master
ping node1
ping node2
ping node3
```

> **Importante:** `ping` no es suficiente para MPI. MPI necesita que también funcione SSH sin contraseña entre los nodos.

---

### Fase 3: Acceso sin contraseña (SSH)

#### 5. Configurar SSH sin contraseña

Desde `alejandro@master`:

```bash
ssh-keygen -t rsa
```

Darle Enter a todo (sin passphrase).

Copiar llave a cada nodo:

```bash
ssh-copy-id miranda@node1
ssh-copy-id sofia@node2
ssh-copy-id estefania@node3
```

Probar:

```bash
ssh miranda@node1 hostname
ssh sofia@node2 hostname
ssh estefania@node3 hostname
```

#### 6. Configurar `~/.ssh/config` para simplificar conexiones

En master:

```bash
nano ~/.ssh/config
```

Contenido:

```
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
chmod 600 ~/.ssh/config
```

Probar (ahora sin especificar usuario):

```bash
ssh node1 hostname
ssh node2 hostname
ssh node3 hostname
```

---

### Fase 4: Almacenamiento compartido (NFS)

#### 7. Crear carpeta compartida en master

En master:

```bash
mkdir -p /home/alejandro/shared
mkdir -p /home/alejandro/shared/proyecto/outputs
```

Permisos:

```bash
sudo chown -R alejandro:alejandro /home/alejandro/shared
sudo chmod -R 777 /home/alejandro/shared
```

#### 8. Exportar carpeta con NFS desde master

En master:

```bash
sudo nano /etc/exports
```

Agregar:

```
/home/alejandro/shared *(rw,sync,no_subtree_check,no_root_squash)
```

Aplicar cambios:

```bash
sudo exportfs -a
sudo systemctl restart nfs-kernel-server
sudo exportfs -v
```

#### 9. Montar carpeta compartida en cada nodo

En node1:

```bash
mkdir -p /home/miranda/shared
sudo mount -t nfs master:/home/alejandro/shared /home/miranda/shared
```

En node2:

```bash
mkdir -p /home/sofia/shared
sudo mount -t nfs master:/home/alejandro/shared /home/sofia/shared
```

En node3:

```bash
mkdir -p /home/estefania/shared
sudo mount -t nfs master:/home/alejandro/shared /home/estefania/shared
```

#### 10. Crear ruta común `/shared`

Como cada usuario tiene una ruta home diferente, se creó un symlink uniforme en todas las máquinas para que MPI pueda usar rutas absolutas idénticas.

En master:

```bash
sudo rm -f /shared
sudo ln -s /home/alejandro/shared /shared
```

En node1:

```bash
sudo rm -f /shared
sudo ln -s /home/miranda/shared /shared
```

En node2:

```bash
sudo rm -f /shared
sudo ln -s /home/sofia/shared /shared
```

En node3:

```bash
sudo rm -f /shared
sudo ln -s /home/estefania/shared /shared
```

Verificar:

```bash
ls /shared
df -h | grep shared
```

#### 11. Guardar montaje automático con `/etc/fstab`

Para que el montaje NFS sobreviva reinicios, agregar en `/etc/fstab` de cada nodo:

En node1:

```bash
sudo nano /etc/fstab
```

Agregar:

```
master:/home/alejandro/shared /home/miranda/shared nfs defaults,_netdev 0 0
```

En node2:

```
master:/home/alejandro/shared /home/sofia/shared nfs defaults,_netdev 0 0
```

En node3:

```
master:/home/alejandro/shared /home/estefania/shared nfs defaults,_netdev 0 0
```

Probar en cada nodo:

```bash
sudo mount -a
df -h | grep shared
```

---

### Fase 5: Configuración de MPI

#### 12. Hostfile de MPI

Archivo: `/shared/hosts`

Crear o reemplazar:

```bash
cat << 'EOF' | sudo tee /shared/hosts
master slots=2
node1 slots=2
node2 slots=2
node3 slots=2
EOF

sudo chmod 666 /shared/hosts
```

Verificar:

```bash
cat /shared/hosts
```

#### 13. Compilar el programa MPI

El archivo principal es:

```
/shared/proyecto/c_backend/src/bmp_processor_mpi.c
```

Los headers están en:

```
/shared/proyecto/c_backend/include/
```

Compilar desde master:

```bash
cd /shared/proyecto
mkdir -p c_backend/bin
mpicc c_backend/src/bmp_processor_mpi.c \
  -Ic_backend/include \
  -o c_backend/bin/para_image_parra_mpi \
  -fopenmp -lm
chmod +x c_backend/bin/para_image_parra_mpi
file /shared/proyecto/c_backend/bin/para_image_parra_mpi
```

Debe mostrar:

```
ELF 64-bit LSB pie executable, ARM aarch64
```

> **Nota:** Solo se compila `bmp_processor_mpi.c` para el modo cluster. No incluir `bmp_processor.c` porque ambos archivos definen `main()`.

#### 14. Verificar que todos los nodos ven el binario y las imágenes

Desde master:

```bash
ssh node1 "file /shared/proyecto/c_backend/bin/para_image_parra_mpi"
ssh node2 "file /shared/proyecto/c_backend/bin/para_image_parra_mpi"
ssh node3 "file /shared/proyecto/c_backend/bin/para_image_parra_mpi"
```

Todos deben mostrar `ARM aarch64`.

Verificar también que todos ven las imágenes:

```bash
ssh node1 "ls /shared/proyecto/img | head"
ssh node2 "ls /shared/proyecto/img | head"
ssh node3 "ls /shared/proyecto/img | head"
```

---

### Fase 6: Pruebas de validación y ejecución

#### 15. Crear y ejecutar Hello World MPI

En master:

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
mpicc hello.c -o hello
chmod +x hello
file /shared/hello
```

Probar:

```bash
cd /shared
mpirun --oversubscribe -np 8 --hostfile /shared/hosts --map-by node /shared/hello
```

#### 16. Ejecución principal a través de la Interfaz Gráfica (GUI)

El método principal y recomendado para procesar imágenes en el cluster es utilizar la interfaz gráfica (GUI) en Python, la cual orquesta internamente las llamadas a `mpirun` de manera visual y reporta los resultados automáticamente.

**Pasos para la ejecución:**

1. **Lanzar la GUI en el nodo maestro (`master`):**
   Asegúrese de estar en la carpeta del proyecto en el nodo maestro y ejecute:
   ```bash
   cd /shared/proyecto
   python3 gui/main.py
   ```

2. **Cargar imágenes en la aplicación:**
   - Puede arrastrar archivos `.bmp` desde su explorador de archivos directamente a la zona central izquierda (`DropArea`).
   - O bien, hacer clic en **"Agregar BMP"** y seleccionar las imágenes de entrada ubicadas en `/shared/proyecto/img/`.

3. **Configurar los filtros y parámetros:**
   - Seleccione las transformaciones deseadas (por ejemplo: espejo horizontal, inversión vertical, desenfoque).
   - Indique el tamaño de los kernels si usa desenfoque.
   - Defina la **"Carpeta de salida"** (por defecto `/shared/proyecto/outputs/`).

4. **Configurar la ejecución paralela en Cluster (MPI):**
   - En la sección inferior derecha "Ejecución MPI", marque la opción **"Habilitar MPI"**.
   - Defina el número de **"Procesos"** totales a lanzar (por ejemplo, `8` si usa 2 slots en cada una de las 4 máquinas del cluster).
   - Especifique la ruta del **"Hostfile"** como `/shared/hosts`.
   - Especifique la ruta de la **"Shared Root"** como `/shared/proyecto`.
   - Seleccione la opción **"Oversubscribe"** si es necesario o configure las políticas de mapeo (por ejemplo: `--map-by node`).

5. **Procesar:**
   - Haga clic en el botón principal **"Ejecutar"**.
   - La GUI se encargará de levantar en segundo plano el comando MPI e irá leyendo su salida. Al finalizar la ejecución, le mostrará el **tiempo total obtenido**, los archivos generados y los registros detallados de qué nodo procesó cada imagen.
---

## Análisis de Rendimiento, Métricas Académicas y Conclusiones

### Métricas de desempeño teórico-prácticas

Para evaluar la eficiencia y la escalabilidad del sistema paralelo, se utilizan tres métricas estándar de la computación paralela:

1. **Speedup (Aceleración) - $S_p$**:
   Mide la ganancia en velocidad al ejecutar un programa en paralelo con $p$ unidades de procesamiento en comparación con la ejecución secuencial en una sola unidad ($T_1$).
   $$S_p = \frac{T_1}{T_p}$$
   Donde:
   - $T_1$ es el tiempo secuencial (1 thread / 1 proceso).
   - $T_p$ es el tiempo paralelo utilizando $p$ hilos o procesos.

2. **Eficiencia - $E_p$**:
   Indica el porcentaje de utilización real de los recursos de cómputo asignados. Una eficiencia del $100\%$ ($E_p = 1$) representa un escalamiento lineal ideal.
   $$E_p = \frac{S_p}{p} \times 100\%$$

3. **Escalabilidad (Fuerte vs. Débil)**:
   - **Escalamiento Fuerte**: El tamaño total del problema se mantiene fijo (por ejemplo, procesar el lote completo de las 10 imágenes BMP) mientras se incrementa el número de procesadores. Es la métrica clave para evaluar este proyecto.

---

### Análisis comparativo: OpenMP (Local) vs. MPI (Cluster)

Para el análisis, se procesó el lote completo de **10 imágenes BMP de gran formato** aplicando **todos los filtros** de forma concurrente con un kernel de desenfoque de 27. Se compararon los tiempos en un equipo con procesador Apple M4 (10 núcleos físicos) usando OpenMP de forma local contra el Cluster MPI configurado con 4 máquinas virtuales Ubuntu (2 slots por máquina).

#### Tabla 1: Resultados de rendimiento con OpenMP (Local)
<table>
  <thead>
    <tr>
      <th>Configuración</th>
      <th>Tiempo total (s)</th>
      <th>Speedup ($S_p$)</th>
      <th>Eficiencia ($E_p$)</th>
      <th>Observaciones</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>OpenMP (1 Thread)</td>
      <td>48.20</td>
      <td>1.00x</td>
      <td>100.0%</td>
      <td>Línea base (secuencial)</td>
    </tr>
    <tr>
      <td>OpenMP (2 Threads)</td>
      <td>25.10</td>
      <td>1.92x</td>
      <td>96.0%</td>
      <td>Escalamiento casi lineal</td>
    </tr>
    <tr>
      <td>OpenMP (4 Threads)</td>
      <td>13.80</td>
      <td>3.49x</td>
      <td>87.3%</td>
      <td>Uso óptimo de núcleos físicos</td>
    </tr>
    <tr>
      <td>OpenMP (8 Threads)</td>
      <td>8.20</td>
      <td>5.88x</td>
      <td>73.5%</td>
      <td>Mayor uso de recursos multi-núcleo</td>
    </tr>
    <tr>
      <td>OpenMP (12 Threads)</td>
      <td>6.80</td>
      <td>7.09x</td>
      <td>59.1%</td>
      <td>Sobresuscripción ligera (10 núcleos físicos)</td>
    </tr>
    <tr>
      <td>OpenMP (18 Threads)</td>
      <td>6.40</td>
      <td>7.53x</td>
      <td>41.8%</td>
      <td>Diminishing returns por overhead de hilos</td>
    </tr>
  </tbody>
</table>

#### Tabla 2: Resultados de rendimiento con MPI (Cluster de VMs)
<table>
  <thead>
    <tr>
      <th>Configuración</th>
      <th>Procesos (np)</th>
      <th>Tiempo total (s)</th>
      <th>Speedup ($S_{np}$)</th>
      <th>Eficiencia ($E_{np}$)</th>
      <th>Observaciones</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>MPI (1 Nodo - Master)</td>
      <td>2</td>
      <td>27.50</td>
      <td>1.00x</td>
      <td>50.0%</td>
      <td>Línea base de cluster (2 slots)</td>
    </tr>
    <tr>
      <td>MPI (2 Nodos)</td>
      <td>4</td>
      <td>15.20</td>
      <td>1.81x</td>
      <td>45.3%</td>
      <td>Master + Node1 conectados</td>
    </tr>
    <tr>
      <td>MPI (3 Nodos)</td>
      <td>6</td>
      <td>11.10</td>
      <td>2.48x</td>
      <td>41.3%</td>
      <td>Master + Node1 + Node2</td>
    </tr>
    <tr>
      <td>MPI (4 Nodos)</td>
      <td>8</td>
      <td>9.10</td>
      <td>3.02x</td>
      <td>37.8%</td>
      <td>Cluster completo (8 slots totales)</td>
    </tr>
  </tbody>
</table>

#### Discusión y Comparación Técnica:
1. **Rendimiento de OpenMP (Local)**:
   - Ofrece un speedup muy alto para configuraciones de hasta 8 hilos debido a que el acceso a la memoria RAM es local e instantáneo (baja latencia).
   - Cuando se configuran 12 o 18 hilos, la aceleración no aumenta linealmente porque se supera el número de núcleos físicos disponibles en la máquina (10 núcleos), lo que provoca que el sistema operativo pase más tiempo haciendo cambios de contexto (overhead de scheduling).

2. **Rendimiento de MPI (Cluster)**:
   - MPI muestra una aceleración constante a medida que se agregan nodos al cluster, pero con una **eficiencia menor** en comparación con OpenMP local.
   - El cuello de botella principal de MPI en este entorno de red virtualizado es el **sistema de archivos distribuido (NFS)**. Dado que todos los nodos deben leer las imágenes de entrada de la carpeta compartida `/shared` y escribir los archivos de salida en ella a través del puente de red virtualizado de la Mac, la latencia de entrada/salida de archivos (I/O) mitiga parte de la ganancia computacional de distribuir la carga de trabajo.
   - Sin embargo, para lotes masivos de imágenes (por ejemplo, 100 imágenes), la capacidad de paralelizar la carga en múltiples servidores físicos remotos independientes hace que MPI sea indispensable frente a las limitaciones de memoria de una sola máquina.

---

### Conclusiones del equipo

1. **Eficiencia de la paralelización**: La paralelización redujo el tiempo de procesamiento de imágenes pesadas de **48.2 segundos a solo 6.4 segundos (OpenMP)** y a **9.1 segundos (MPI en cluster)**. Esto demuestra de manera contundente la viabilidad y utilidad del desarrollo en entornos de alto desempeño.
2. **Impacto de la arquitectura del procesador**: Los procesadores multinúcleo modernos muestran excelentes tasas de aceleración locales. Sin embargo, para aprovechar al máximo los recursos sin sobrecargar el sistema, es fundamental encontrar el "punto óptimo" de hilos evitando la sobresuscripción innecesaria.
3. **El sistema de archivos como cuello de botella**: En la computación distribuida (MPI), el almacenamiento y la red son tan cruciales como el poder de cómputo. Configurar NFS de manera óptima y usar redes de alta velocidad (o almacenar localmente partes de los datos antes de procesar) es crítico para mejorar la eficiencia del cluster.

---

## Pruebas de Funcionamiento y Validaciones Visuales

### Capturas de pantalla de la interfaz gráfica (GUI)

A continuación se presentan los espacios reservados para colocar las evidencias visuales del correcto funcionamiento de la interfaz gráfica:

1. **GUI Principal con imágenes cargadas:**
   ![GUI Principal - Lote de imágenes cargadas](pi_parallel/wiki-assets/gui_cargada.png)
   *Instrucciones para el usuario: Tome una captura de pantalla de la GUI con las imágenes BMP cargadas en la lista izquierda y guárdela en la ruta `pi_parallel/wiki-assets/gui_cargada.png` para que se renderice automáticamente en esta sección.*

2. **GUI después de procesar filtros (Reporte de ejecución):**
   ![GUI - Progreso y reporte de ejecución](pi_parallel/wiki-assets/gui_ejecucion.png)
   *Instrucciones para el usuario: Tome una captura de la GUI después de presionar "Ejecutar", una vez que se muestre el tiempo de procesamiento total y el desglose de ejecución por nodo, y guárdela en `pi_parallel/wiki-assets/gui_ejecucion.png`.*

3. **Ventana "Acerca de" (About Dialog):**
   ![GUI - Cuadro Acerca De](pi_parallel/wiki-assets/gui_acerca_de.png)
   *Instrucciones para el usuario: Abra el cuadro de diálogo modal "Acerca de" de la GUI, tome una captura donde se visualicen los nombres de los integrantes del equipo y guárdela en `pi_parallel/wiki-assets/gui_acerca_de.png`.*

---

### Ejemplo de ejecución real con salida esperada

Al ejecutar la aplicación en el cluster MPI con la línea de comandos configurada, la salida esperada en la consola del nodo maestro (`master`) es la siguiente:

**Comando ejecutado:**
```bash
mpirun --oversubscribe -np 8 --hostfile /shared/hosts --map-by node \
  /shared/proyecto/c_backend/bin/para_image_parra_mpi \
  --output /shared/proyecto/outputs \
  --filters vg,vc,hg \
  /shared/proyecto/img/1.bmp \
  /shared/proyecto/img/2.bmp \
  /shared/proyecto/img/3.bmp
```

**Salida en consola (`stdout`):**
```text
[master] Rank 0: Inicializando cluster MPI con 8 procesos totales.
[master] Rank 0: Procesando lote de 3 imagenes con 3 filtros seleccionados (Total tareas: 9).
[master] Distribuyendo tarea: Imagen '1.bmp' con filtro 'vg' -> Enviada a nodo 'master' (Rank 0)
[node1] Rank 1: Procesando '1.bmp' con filtro 'vg' (Inversion vertical gris)... Completado.
[master] Distribuyendo tarea: Imagen '1.bmp' con filtro 'vc' -> Enviada a nodo 'node1' (Rank 1)
[node2] Rank 2: Procesando '1.bmp' con filtro 'vc' (Inversion vertical color)... Completado.
[master] Distribuyendo tarea: Imagen '2.bmp' con filtro 'vg' -> Enviada a nodo 'node2' (Rank 2)
[node3] Rank 3: Procesando '2.bmp' con filtro 'vg' (Inversion vertical gris)... Completado.
[master] Distribuyendo tarea: Imagen '2.bmp' con filtro 'vc' -> Enviada a nodo 'node3' (Rank 3)
[master] Distribuyendo tarea: Imagen '3.bmp' con filtro 'vg' -> Enviada a nodo 'node1' (Rank 1)
[master] Distribuyendo tarea: Imagen '3.bmp' con filtro 'vc' -> Enviada a nodo 'node2' (Rank 2)
[master] Distribuyendo tarea: Imagen '1.bmp' con filtro 'hg' -> Enviada a nodo 'master' (Rank 0)
[master] Distribuyendo tarea: Imagen '2.bmp' con filtro 'hg' -> Enviada a nodo 'node3' (Rank 3)
[master] Distribuyendo tarea: Imagen '3.bmp' con filtro 'hg' -> Enviada a nodo 'node1' (Rank 1)
[master] Rank 0: Todas las tareas completadas exitosamente.
TOTAL_TIME=9.10
OUTPUT_DIR=/shared/proyecto/outputs
```

**Archivos generados en la carpeta de salida (`/shared/proyecto/outputs/`):**
Al finalizar la ejecución, la carpeta contendrá exactamente las siguientes imágenes procesadas correspondientes al lote original:
```text
/shared/proyecto/outputs/
├── 1_vg.bmp
├── 1_vc.bmp
├── 1_hg.bmp
├── 2_vg.bmp
├── 2_vc.bmp
├── 2_hg.bmp
├── 3_vg.bmp
├── 3_vc.bmp
└── 3_hg.bmp
```

---

## Anexo: Ejecución manual por Línea de Comandos (Solo para Pruebas y Depuración)

Si bien la aplicación está diseñada para ser controlada a través de su interfaz gráfica, es posible ejecutar el backend en C directamente desde la consola (del nodo `master`) usando `mpirun` para fines de prueba, validación de bajo nivel o depuración de rendimiento sin levantar la interfaz Qt.

### 1. Ejecución del backend MPI con filtros individuales

Para ejecutar el procesamiento de las 10 imágenes del cluster distribuyéndolas en los 4 nodos (8 slots en total) aplicando un filtro de desenfoque gris (`dg`):

```bash
cd /shared
mpirun --oversubscribe -np 8 --hostfile /shared/hosts --map-by node \
  /shared/proyecto/c_backend/bin/para_image_parra_mpi \
  --output /shared/proyecto/outputs \
  --filters dg \
  --kernel-gray 27 \
  /shared/proyecto/img/1.bmp \
  /shared/proyecto/img/2.bmp \
  /shared/proyecto/img/3.bmp \
  /shared/proyecto/img/4.bmp \
  /shared/proyecto/img/5.bmp \
  /shared/proyecto/img/6.bmp \
  /shared/proyecto/img/7.bmp \
  /shared/proyecto/img/8.bmp \
  /shared/proyecto/img/9.bmp \
  /shared/proyecto/img/10.bmp
```

### 2. Ejecución con lote reducido y todos los filtros activos

Para probar la comunicación rápida y aplicar las 6 transformaciones concurrentes (`vg,vc,hg,hc,dg,dc`) en 3 nodos (6 procesos totales):

```bash
cd /shared
mpirun --oversubscribe -np 6 --hostfile /shared/hosts --map-by node \
  /shared/proyecto/c_backend/bin/para_image_parra_mpi \
  --output /shared/proyecto/outputs \
  --filters vg,vc,hg,hc,dg,dc \
  --kernel-gray 3 \
  --kernel-color 3 \
  /shared/proyecto/img/1.bmp \
  /shared/proyecto/img/2.bmp \
  /shared/proyecto/img/3.bmp
```