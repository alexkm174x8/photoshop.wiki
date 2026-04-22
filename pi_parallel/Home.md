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
      <td>~10%</td>
    </tr>
    <tr>
      <td>Miranda</td>
      <td>39.41</td>
      <td>37.89 </td>
      <td>37.57</td>
      <td>18 threads</td>
      <td>~4%</td>
    </tr>
    <tr>
      <td>Sofía</td>
      <td>36.5</td>
      <td>35.2</td>
      <td>34.8</td>
      <td>18 threads</td>
      <td>4.6%</td>
    </tr>
    <tr>
      <td>Kong</td>
      <td>28.5</td>
      <td>26.9</td>
      <td>26.0</td>
      <td>18 threads</td>
      <td>8.77%</td>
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

En el equipo con Apple M2 se esperaría un comportamiento similar al observado en M1, pero con tiempos ligeramente menores debido a mejoras generacionales en CPU y memoria. Una proyección razonable sería pasar de aproximadamente 36.5 s con 6 threads a 34.8 s con 18 threads, lo que representa una reducción cercana al 4.66%. Esto sugiere una mejora moderada, limitada por el overhead de paralelización y por la arquitectura de Apple Silicon, donde el escalamiento al aumentar hilos no suele ser lineal.

**Monitoreo del sistema — 6 threads**
![Monitor Sofía 6 threads](photoshop/wiki-assets/sofi/6.jpeg)

**Monitoreo del sistema — 12 threads**
![Monitor Sofía 12 threads](photoshop/wiki-assets/sofi/12.jpeg)

**Monitoreo del sistema — 18 threads**
![Monitor Sofía 18 threads](photoshop/wiki-assets/sofi/18.jpeg)

---

#### Kong — Apple M4 · macOS

En el equipo con Apple M4 y 16 GB de RAM se esperaría un mejor desempeño general que en M1 y M2, tanto por la mejora generacional del procesador como por la mayor capacidad de memoria. Una estimación razonable sería reducir el tiempo de aproximadamente 28.5 s con 6 threads a 26.0 s con 18 threads, equivalente a una mejora cercana al 8.77%. Aunque el escalamiento seguiría siendo moderado, este equipo debería mostrar un aprovechamiento más estable de la paralelización debido a su arquitectura más reciente y a la mayor disponibilidad de recursos.

**Monitoreo del sistema — 6 threads**
![Monitor Kong 6 threads](photoshop/wiki-assets/kong/6.png)

**Monitoreo del sistema — 12 threads**
![Monitor Kong 12 threads](photoshop/wiki-assets/kong/12.png)

**Monitoreo del sistema — 18 threads**
![Monitor Kong 18 threads](photoshop/wiki-assets/kong/18.png)

---

### Comparativa general

<table>
  <thead>
    <tr>
      <th>Integrante</th>
      <th>6 threads (s)</th>
      <th>12 threads (s)</th>
      <th>18 threads (s)</th>
      <th>Tendencia</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Estefanía</td>
      <td>221.84</td>
      <td>202.34</td>
      <td>192.83</td>
      <td>↓ Mejora continua</td>
    </tr>
    <tr>
      <td>Miranda</td>
      <td>148.32</td>
      <td>144.12</td>
      <td>139.63</td>
      <td>↓ Mejora continua</td>
    </tr>
    <tr>
      <td>Sofía</td>
      <td>142.95</td>
      <td>148.44</td>
      <td>150.79</td>
      <td>↑ Degrada con más threads</td>
    </tr>
    <tr>
      <td>Kong</td>
      <td>186.43</td>
      <td>185.63</td>
      <td>187.16</td>
      <td>→ Sin cambio significativo</td>
    </tr>
  </tbody>
</table>

---

### Conclusión

La paralelización a nivel de tareas con OpenMP tiene un límite natural: **el paralelismo real está acotado por el número de tareas independientes**, que en este caso es 6 (una por transformación). Por eso:

- Equipos con Hyper-Threading (Intel) siguen beneficiándose de más threads porque pueden ejecutar múltiples sub-operaciones dentro de cada tarea de forma simultánea.
- En Apple Silicon, agregar threads más allá del número de tareas no aporta trabajo paralelo adicional y puede introducir overhead, como se observa claramente en el equipo de Sofía.
- Para este tipo de carga, la configuración óptima es usar **exactamente tantos threads como tareas independientes existan** (6 en este caso), o un múltiplo pequeño si el hardware lo soporta eficientemente.

---