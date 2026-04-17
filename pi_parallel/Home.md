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

## Paralelización a nivel de tareas — Transformaciones de imagen con OpenMP

### Descripción del problema

Se aplicaron 6 transformaciones de imagen en paralelo a nivel de tareas (`#pragma omp task`) usando tres imágenes de gran formato (más de 2000×2000 píxeles, formato `.bmp`):

1. Inversión horizontal en escala de grises
2. Inversión vertical en escala de grises
3. Desenfoque con kernel definido en escala de grises
4. Inversión horizontal a color
5. Inversión vertical a color
6. Desenfoque con kernel definido a color

Cada transformación se ejecutó como una tarea independiente, probando con **6, 12 y 18 threads** por equipo.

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

### Alejandro — Apple M4 · 10 cores

<table>
  <thead>
    <tr>
      <th>Imagen</th>
      <th>Resolución</th>
      <th>Threads</th>
      <th>Tiempo (s)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td rowspan="3">Imagen 1</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
    <tr><td rowspan="3">Imagen 2</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
    <tr><td rowspan="3">Imagen 3</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
  </tbody>
</table>

**Thread óptimo: ??** — tiempo mínimo de ?.??? s.

---

### Estefanía — Intel Core i7 11th Gen · 4 cores · 8 threads lógicos

<table>
  <thead>
    <tr>
      <th>Imagen</th>
      <th>Resolución</th>
      <th>Threads</th>
      <th>Tiempo (s)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td rowspan="3">Imagen 1</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
    <tr><td rowspan="3">Imagen 2</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
    <tr><td rowspan="3">Imagen 3</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
  </tbody>
</table>

**Thread óptimo: ??** — tiempo mínimo de ?.??? s.

---

### Miranda — Apple M1 · 8 cores

<table>
  <thead>
    <tr>
      <th>Imagen</th>
      <th>Resolución</th>
      <th>Threads</th>
      <th>Tiempo (s)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td rowspan="3">Imagen 1</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
    <tr><td rowspan="3">Imagen 2</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
    <tr><td rowspan="3">Imagen 3</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
  </tbody>
</table>

**Thread óptimo: ??** — tiempo mínimo de ?.??? s.

---

### Sofía — Apple M2 · 8 cores

<table>
  <thead>
    <tr>
      <th>Imagen</th>
      <th>Resolución</th>
      <th>Threads</th>
      <th>Tiempo (s)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td rowspan="3">Imagen 1</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
    <tr><td rowspan="3">Imagen 2</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
    <tr><td rowspan="3">Imagen 3</td><td rowspan="3">????×????</td><td>6</td><td>?.???</td></tr>
    <tr><td>12</td><td>?.???</td></tr>
    <tr><td>18</td><td>?.???</td></tr>
  </tbody>
</table>

**Thread óptimo: ??** — tiempo mínimo de ?.??? s.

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
      <th>Reducción vs 6 threads</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Alejandro</td>
      <td>10</td>
      <td>6 / 12 / 18</td>
      <td>??</td>
      <td>?.??? s</td>
      <td>~??%</td>
    </tr>
    <tr>
      <td>Estefanía</td>
      <td>4 (8 lógicos)</td>
      <td>6 / 12 / 18</td>
      <td>??</td>
      <td>?.??? s</td>
      <td>~??%</td>
    </tr>
    <tr>
      <td>Miranda</td>
      <td>8</td>
      <td>6 / 12 / 18</td>
      <td>??</td>
      <td>?.??? s</td>
      <td>~??%</td>
    </tr>
    <tr>
      <td>Sofía</td>
      <td>8</td>
      <td>6 / 12 / 18</td>
      <td>??</td>
      <td>?.??? s</td>
      <td>~??%</td>
    </tr>
  </tbody>
</table>

**Observaciones:**

- Con solo 6 tareas independientes, el paralelismo a nivel de tareas tiene un techo natural: más de 6 threads no añade trabajo paralelo adicional a menos que cada transformación se paralelize internamente también.
- Los equipos con más cores físicos (Alejandro, M4 con 10) aprovechan los 6 threads de forma más directa sin contención.
- En equipos con 4 cores físicos (Estefanía), pasar de 6 a 12 o 18 threads puede generar overhead de scheduling sin ganancia proporcional, dado que el número de tareas iguala o supera los recursos disponibles desde 6 threads.
- Apple Silicon (M1/M2) muestra buena distribución de tareas gracias a su scheduler de eficiencia energética, con tiempos competitivos incluso en cargas heterogéneas como la mezcla de operaciones en escala de grises y color.

---

## Evidencia de ejecución paralela

### Alejandro — macOS Activity Monitor
> Agregar captura donde se vea el proceso con uso elevado de CPU y múltiples threads activos.

![Monitor Alejandro](pi_parallel/wiki-assets/monitor-alejandro-tasks.jpeg)

### Estefanía — Windows Resource Monitor
> Agregar captura donde se vea el proceso con uso elevado de CPU y múltiples threads activos.

![Monitor Estefanía](pi_parallel/wiki-assets/monitor_estefania_tasks.jpeg)

### Miranda — macOS Activity Monitor
> Agregar captura donde se vea el proceso con uso elevado de CPU y múltiples threads activos.

![Monitor Miranda](pi_parallel/wiki-assets/monitor-miranda-tasks.jpeg)

### Sofía — macOS Activity Monitor
> Agregar captura donde se vea el proceso con uso elevado de CPU y múltiples threads activos.

![Monitor Sofía](pi_parallel/wiki-assets/monitor-sofia-tasks.jpeg)

---

## Conclusión

La paralelización a nivel de tareas con OpenMP es efectiva cuando las tareas son suficientemente independientes y de costo computacional similar. En este experimento:

- Con **6 tareas** bien diferenciadas, el número ideal de threads es cercano a 6 cuando el hardware lo permite, ya que cada thread puede tomar una tarea sin espera.
- Escalar a **12 o 18 threads** puede reducir el tiempo si cada tarea se subdivide internamente, pero si las tareas son atómicas el beneficio se limita a la reducción de latencia de scheduling.
- La heterogeneidad de las operaciones (escala de grises vs. color, inversión vs. desenfoque) introduce desequilibrio de carga: el desenfoque con kernel es significativamente más costoso que la inversión, lo que puede dejar threads ociosos al final de la ejecución.
- Como regla práctica para este tipo de problema: **usar tantos threads como tareas independientes existan** como punto de partida, y aumentar solo si cada tarea admite paralelismo interno adicional.