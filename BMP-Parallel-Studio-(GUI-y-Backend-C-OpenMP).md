
## 1. Objetivo de esta wiki
Esta documentación describe, cómo cada elemento gráfico de la GUI se conecta con el backend y qué proceso detona, desde la interacción del usuario hasta la generación de archivos BMP de salida.

## 2. Alcance técnico
Cubre estas capas:

1. GUI en Python/PySide6.
2. Validación y construcción de la solicitud de procesamiento.
3. Wrapper Python que convierte solicitud a CLI.
4. Ejecutable C/OpenMP que parsea argumentos y procesa imágenes.
5. Generación de salidas y retorno de métricas a la GUI.

## 3. Arquitectura general

```mermaid
flowchart LR
    U[Usuario] --> G[GUI PySide6]
    G --> V[Validación en MainWindow]
    V --> R[ProcessingRequest]
    R --> W[BackendRunner]
    W --> C[Ejecutable C/OpenMP]
    C --> O[Archivos BMP de salida]
    C --> T["stdout: TOTAL_TIME + OUTPUT_DIR"]
    T --> W
    W --> G
    G --> U
```

## 4. Inventario de componentes por capa

| Capa | Componente | Responsabilidad principal |
|---|---|---|
| GUI | `MainWindow` | Construcción de interfaz, eventos, validaciones, ejecución |
| GUI | `DropArea` | Arrastrar/soltar archivos BMP |
| GUI | `AboutDialog` | Información del equipo |
| GUI | `styles.qss` | Estilos visuales de widgets |
| Integración | `ProcessingRequest` | Comunicacipon de datos GUI y backend |
| Integración | `BackendRunner` | Construir comando CLI, ejecutar binario, parsear salida |
| Backend C | `bmp_processor.c` | Parsear flags, validar, orquestar filtros paralelos |
| Backend C | `bmp_filters_core.h` | `vg`, `vc`, `dc` |
| Backend C | `bmp_filters_extended.h` | `hg`, `hc`, `dg` |

## 5. Mapa de elementos gráficos y procesos relacionados 

| Elemento gráfico | Evento UI | Función Python | Dato que genera | Parseo en C | Función C final o efecto |
|---|---|---|---|---|---|
| Zona `DropArea` | Soltar archivos | `DropArea.dropEvent()` → señal `files_dropped` → `MainWindow.add_images()` | `image_paths` (rutas BMP) | `argv[]` posicionales (imágenes) en `main()` | Se usan como entradas para todos los filtros activos |
| Botón `Agregar BMP` | Clic | `MainWindow.select_images()` → `MainWindow.add_images()` | `image_paths` | `argv[]` posicionales | Se usan como entradas para todos los filtros activos |
| Botón `Quitar seleccion` | Clic | `MainWindow.remove_selected_images()` | `image_paths` depurado | Menos imágenes en `argv[]` | Menos iteraciones del loop por imagen |
| Botón `Limpiar lista` | Clic | `MainWindow.clear_images()` | `image_paths=[]` | No hay imágenes para enviar | `validate_request()` bloquea ejecución |
| `QListWidget image_list` | Selección múltiple | Selección Qt y `remove_selected_images()` | Conjunto de rutas a eliminar | Impacta `argv[]` final | Ajusta el lote real a procesar |
| Label contador `N/10` | Refresco de lista | `MainWindow.refresh_image_list()` | Estado visual de precondición | - | - (solo UI) |
| Checkbox `Todas` | Marcar/desmarcar | `MainWindow.toggle_all_filters()` | Estado masivo de filtros | Construye `--filters` vía `selected_filters()` | Activa/desactiva funciones C de filtros |
| Checkbox `vg` | Marcar | `selected_filters()` incluye `vg` | `--filters ...vg...` | `parse_filters()` pone `filters.vg=1` | `inv_img()` → salida `_vg.bmp` |
| Checkbox `vc` | Marcar | `selected_filters()` incluye `vc` | `--filters ...vc...` | `parse_filters()` pone `filters.vc=1` | `inv_img_color()` → salida `_vc.bmp` |
| Checkbox `hg` | Marcar | `selected_filters()` incluye `hg` | `--filters ...hg...` | `parse_filters()` pone `filters.hg=1` | `inv_img_grey_horizontal()` → salida `_hg.bmp` |
| Checkbox `hc` | Marcar | `selected_filters()` incluye `hc` | `--filters ...hc...` | `parse_filters()` pone `filters.hc=1` | `inv_img_color_horizontal()` → salida `_hc.bmp` |
| Checkbox `dg` | Marcar | `selected_filters()` incluye `dg` | `--filters ...dg...` | `parse_filters()` pone `filters.dg=1` | `desenfoque()` → salida `_dg.bmp` |
| Checkbox `dc` | Marcar | `selected_filters()` incluye `dc` | `--filters ...dc...` | `parse_filters()` pone `filters.dc=1` | `desenfoque_color()` → salida `_dc.bmp` |
| Spin `Kernel gris` | Ajustar valor | `MainWindow.validate_request()` | `kernel_gray` → `--kernel-gray N` | `main()` parsea `--kernel-gray` | Parámetro de `desenfoque(..., kernel_gray)` |
| Spin `Kernel color` | Ajustar valor | `MainWindow.validate_request()` | `kernel_color` → `--kernel-color N` | `main()` parsea `--kernel-color` | Parámetro de `desenfoque_color(..., kernel_color)` |
| Campo `output_dir_edit` | Definir ruta | `MainWindow.select_output_dir()` / lectura en `validate_request()` | `--output <ruta>` | `main()` parsea `--output` y valida/crea carpeta | Carpeta destino de todos los BMP |
| Campo `Tiempo total` | Post-ejecución | `MainWindow.on_processing_finished()` | Muestra `result.execution_time` | C imprime `TOTAL_TIME=<seg>` | Retroalimentación visual al usuario |
| Botón `Ejecutar` | Clic | `MainWindow.start_processing()` → `ProcessingWorker.run()` → `BackendRunner.run()` | `ProcessingRequest` y comando CLI completo | `main()` parsea flags y ejecuta secciones OpenMP | Procesamiento completo + outputs |
| Menú/Botón `Acerca de` | Clic | `MainWindow.show_about_dialog()` | - | - | Sin impacto en backend |


## 6. Flujo por ejecución

```mermaid
sequenceDiagram
    participant U as Usuario
    participant MW as MainWindow (GUI)
    participant WK as ProcessingWorker (QThread)
    participant BR as BackendRunner
    participant C as C/OpenMP

    U->>MW: Carga BMP + selecciona filtros + kernels + output
    U->>MW: Clic en Ejecutar
    MW->>MW: validate_request()
    MW->>WK: Crear hilo y mover worker
    WK->>BR: run(request)
    BR->>C: subprocess.run(comando CLI)
    C->>C: parse args + validar + procesar filtros en paralelo
    C-->>BR: stdout TOTAL_TIME, OUTPUT_DIR
    BR-->>WK: ProcessingResult
    WK-->>MW: finished(result)
    MW-->>U: Muestra tiempo, ruta y mensaje de éxito
```

## 7. GUI a Backend (`ProcessingRequest`)
Campos:

1. `image_paths`: rutas absolutas BMP.
2. `output_dir`: carpeta destino.
3. `filters`: lista entre `vg, vc, hg, hc, dg, dc`.
4. `kernel_gray`: obligatorio si `dg`.
5. `kernel_color`: obligatorio si `dc`.

Comando que arma el wrapper:

```bash
para_image_parra --output <carpeta> --filters <lista_csv> [--kernel-gray N] [--kernel-color N] <img1.bmp> ... <imgN.bmp>
```

## 8. Parseo y orquestación en C
`main()` en C hace:

1. Parseo de `--output`, `--filters`, `--kernel-gray`, `--kernel-color`.
2. Validaciones globales (imágenes, extensión BMP, límite, kernels, output).
3. Iteración por imagen.
4. Ejecución de filtros con `#pragma omp parallel sections`.
5. Reporte por stdout:
   - `TOTAL_TIME=<segundos>`
   - `OUTPUT_DIR=<ruta>`

## 9. Relación entre filtro GUI, argumento CLI, función C y archivo generado

| GUI | Código CLI | Función C | Tipo de transformación | Sufijo salida |
|---|---|---|---|---|
| Inversión vertical gris | `vg` | `inv_img()` | Volteo vertical + gris | `_vg.bmp` |
| Inversión vertical color | `vc` | `inv_img_color()` | Volteo vertical color | `_vc.bmp` |
| Espejo horizontal gris | `hg` | `inv_img_grey_horizontal()` | Espejo horizontal + gris | `_hg.bmp` |
| Espejo horizontal color | `hc` | `inv_img_color_horizontal()` | Espejo horizontal color | `_hc.bmp` |
| Desenfoque gris | `dg` | `desenfoque()` | Box blur 2 pasadas en gris | `_dg.bmp` |
| Desenfoque color | `dc` | `desenfoque_color()` | Box blur 2 pasadas a color | `_dc.bmp` |

## 10. Validaciones por capa

| Capa | Validación |
|---|---|
| GUI | Solo `.bmp` |
| GUI | Máximo 10 imágenes |
| GUI | Al menos una imagen |
| GUI | Al menos un filtro |
| GUI | Kernel impar y positivo para `dg`/`dc` |
| GUI | Carpeta de salida no vacía |
| C | Revalida extensión `.bmp` |
| C | Revalida límite de imágenes |
| C | Revalida kernels y parseo entero |

## 11. Manejo de concurrencia
Modelo de concurrencia en dos niveles:

1. GUI: `QThread` evita congelar la interfaz mientras corre backend.
2. C/OpenMP: `parallel sections` ejecuta filtros independientes en paralelo sobre cada imagen.

## 12. Entradas y salidas observables

| Entrada | Origen | Salida |
|---|---|---|
| Ruta de imágenes | Drag&drop / selector | Lista en `QListWidget` |
| Filtros seleccionados | Checkboxes | `--filters` CSV |
| Kernels | `QSpinBox` | `--kernel-gray`, `--kernel-color` |
| Carpeta output | `QFileDialog` | Carpeta creada/uso existente |
| Resultado backend | `stdout` | Tiempo en GUI + archivos BMP |

Fórmula de archivos esperados:
`total_esperado = cantidad_imagenes * cantidad_filtros_seleccionados`

## 13. Trazabilidad por funcionalidad

### 13.1 Carga de imágenes
Ruta técnica: `DropArea/select_images` → `add_images` → `image_paths` → `ProcessingRequest.image_paths`.

### 13.2 Selección de transformaciones
Ruta técnica: checkboxes → `selected_filters()` → `ProcessingRequest.filters` → `--filters` → `parse_filters()` en C.

### 13.3 Configuración de desenfoque
Ruta técnica: spins de kernel → `validate_request()` → `ProcessingRequest.kernel_*` → flags CLI → `desenfoque`/`desenfoque_color`.

### 13.4 Ejecución de procesamiento
Ruta técnica: `start_processing()` → `ProcessingWorker.run()` → `BackendRunner.run()` → `subprocess.run()` → `main()` C/OpenMP.

### 13.5 Retorno de resultados a GUI
Ruta técnica: stdout C (`TOTAL_TIME`, `OUTPUT_DIR`) → regex wrapper → `ProcessingResult` → `on_processing_finished()`.

## 14. Sección para video demostrativo 
[[text](url)](https://canva.link/djug5utf4lrcuh5)


## 15. Runbook de Ejecución 
---

## 1) Requisitos previos

- Python 3.10 o superior  
- `pip`  
- Compilador C con soporte OpenMP  
- Dependencia GUI:
```bash
pip install PySide6
```

---

## 2) Ubicación de trabajo

Todos los comandos se ejecutan desde la carpeta raíz del proyecto:

```bash
proyecto/
```

---

## 3) Compilación del backend (C/OpenMP)

### Windows (MinGW)
```bash
mkdir c_backend\bin
gcc -fopenmp c_backend/src/bmp_processor.c -o c_backend/bin/para_image_parra.exe
```

### Linux
```bash
mkdir -p c_backend/bin
gcc -fopenmp c_backend/src/bmp_processor.c -o c_backend/bin/para_image_parra
```

### macOS
```bash
mkdir -p c_backend/bin
gcc -fopenmp c_backend/src/bmp_processor.c -o c_backend/bin/para_image_parra
```

---

## 4) Ejecutar la interfaz gráfica

### Windows
```bash
python gui/main.py
```

### Linux/macOS
```bash
python3 gui/main.py
```

---

## 5) Verificación rápida de funcionamiento

1. La ventana abre con el título: `BMP Parallel Studio`.
2. Se puede cargar al menos una imagen `.bmp`.
3. Se puede seleccionar uno o más filtros.
4. Al ejecutar, se generan archivos en la carpeta de salida con formato:
   - `<nombre>_vg.bmp`
   - `<nombre>_vc.bmp`
   - `<nombre>_hg.bmp`
   - `<nombre>_hc.bmp`
   - `<nombre>_dg.bmp`
   - `<nombre>_dc.bmp`
5. El campo de tiempo en GUI se llena al terminar.
6. La barra de estado muestra la ruta esperada del backend.

---

## 6) Ejecución manual del backend

Ejemplo general:

```bash
para_image_parra --output outputs --filters vg,hc,dg --kernel-gray 27 imagen1.bmp imagen2.bmp
```

En Windows, si estás en la raíz del proyecto:

```bash
c_backend/bin/para_image_parra.exe --output outputs --filters vg,hc,dg --kernel-gray 27 imagen1.bmp
```

---