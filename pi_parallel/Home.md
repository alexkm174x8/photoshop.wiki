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

<img width="575" height="455" alt="output (1)" src="https://github.com/user-attachments/assets/54369ecb-a712-4bfb-ad14-db834e91ec37" />


---

### Conclusión

A partir de los resultados obtenidos, se observa que la paralelización mediante OpenMP permite mejorar el rendimiento, pero su efectividad depende significativamente de la arquitectura del procesador y del número de threads utilizados.

En el caso del equipo con Intel Core i7 de 11ª generación, se logró la mayor mejora (~10.46%), evidenciando un mejor aprovechamiento de la ejecución concurrente gracias al Hyper-Threading, que permite manejar múltiples hilos por núcleo de manera más eficiente. Sin embargo, incluso en este caso, el beneficio disminuye conforme aumenta el número de threads debido al overhead de sincronización y la competencia por recursos.

Por otro lado, en los equipos con Apple Silicon (M1, M2 y M4), el comportamiento fue más variable. El M1 mostró una mejora moderada (~4.67%), mientras que el M2 no presentó mejoras, e incluso empeoró el rendimiento al incrementar los threads. En el caso del M4, se identificó un punto óptimo en 12 threads, después del cual el desempeño disminuye. Esto confirma que en estas arquitecturas, el escalamiento no es lineal y puede verse limitado por factores como la arquitectura híbrida de núcleos, la ausencia de Hyper-Threading y el acceso a memoria.

En conjunto, los resultados demuestran que incrementar el número de threads no garantiza una mejora en el rendimiento. Existe un punto a partir del cual el costo de gestionar la paralelización supera los beneficios, por lo que es fundamental identificar el número óptimo de threads para cada sistema y tipo de carga de trabajo.

---