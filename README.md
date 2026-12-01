# SafeVision EPP

Aplicación de escritorio para visualizar detecciones de elementos de protección personal (EPP) en video mediante modelos YOLO.

![Python](https://img.shields.io/badge/Python-3.x-yellow.svg)
![YOLO](https://img.shields.io/badge/YOLO-v8%20%7C%20v11-111F68.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8.svg?logo=opencv&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C.svg?logo=pytorch&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-brightgreen.svg)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

SafeVision EPP permite cargar modelos YOLO y visualizar detecciones en video. El dashboard permite seleccionar cámaras locales o configurar fuentes de video de cámaras IP. La aplicación se ejecuta con Python desde `dashboard.py`.

---

## Características principales

- Interfaz de escritorio con CustomTkinter.
- Carga manual de modelos `.pt` y `.engine`.
- Uso de cámaras locales y cámaras IP como fuentes de video.
- Visualización de detecciones y alertas relacionadas con EPP.
- Notebook para explorar datos y revisar el proceso de entrenamiento.
- Artefactos seleccionados de ocho entrenamientos para documentar la evolución del proyecto.

## Clases detectadas

El modelo de detección fue entrenado para reconocer estas 10 clases:

- `Hardhat`: casco de seguridad.
- `Mask`: mascarilla.
- `NO-Hardhat`: ausencia de casco.
- `NO-Mask`: ausencia de mascarilla.
- `NO-Safety Vest`: ausencia de chaleco de seguridad.
- `Person`: persona.
- `Safety Cone`: cono de seguridad.
- `Safety Vest`: chaleco de seguridad.
- `Machinery`: maquinaria.
- `Vehicle`: vehículo.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Python | Lenguaje principal |
| CustomTkinter y Tkinter | Interfaz de escritorio |
| Ultralytics YOLO | Detección de objetos |
| OpenCV | Captura y procesamiento de video |
| PyTorch | Ejecución de modelos |
| NumPy | Operaciones numéricas |
| Pillow | Manejo de imágenes |
| Jupyter Notebook | Exploración y documentación del entrenamiento |

## Estructura del repositorio

```text
.
├── dashboard.py
├── notebook.ipynb
├── ppe_data.yaml
├── requirements.txt
├── README.md
├── README_installacion.md
├── docs/
│   └── metricas/
│       ├── map50_95.png
│       ├── precision.png
│       └── recall.png
└── runs/
    └── detect/
        ├── train-4/
        │   ├── args.yaml
        │   ├── results.csv
        │   ├── results.png
        │   └── weights/
        │       └── best.pt
        ├── train-13/
        │   ├── args.yaml
        │   ├── confusion_matrix_normalized.png
        │   ├── results.csv
        │   ├── results.png
        │   └── weights/
        │       └── best.pt
        └── train-15/ … train-20/
```

## Requisitos

- Windows y Python 3.
- Una cámara local o una cámara IP accesible desde el equipo.
- Un modelo YOLO `.pt` o `.engine`, que se selecciona desde la interfaz.
- Para ejecutar el notebook: Jupyter y el dataset, que no está incluido.

Para inferencia GPU se necesita una GPU NVIDIA, un driver compatible y una versión de CUDA compatible con PyTorch. Los modelos TensorRT `.engine` también requieren versiones compatibles de TensorRT, CUDA y drivers, y no necesariamente son portables entre equipos.

Consulta la [guía de instalación](README_installacion.md) para obtener instrucciones específicas sobre PyTorch y CUDA.

## Instalación y ejecución

Desde PowerShell, en la raíz del repositorio:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Para verificar la instalación de PyTorch y CUDA:

```powershell
python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA disponible:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'no detectada')"
```

Si necesitas inferencia con GPU, consulta primero la [guía de instalación](README_installacion.md) y el [selector oficial de PyTorch](https://pytorch.org/get-started/locally/) para elegir una versión compatible con tu equipo. La instalación CUDA `cu132` documentada en la guía corresponde al entorno de desarrollo y puede no ser adecuada para otros equipos.

Inicia el dashboard con:

```powershell
python dashboard.py
```

El dashboard permite seleccionar el modelo y configurar las cámaras desde la interfaz. Para cámaras IP, utiliza una dirección accesible desde tu red; no publiques en el repositorio direcciones privadas, credenciales ni enlaces de cámaras reales.

## Métricas de entrenamiento

Las siguientes gráficas comparan los entrenamientos 4, 13, 15, 16, 17, 18, 19 y 20. Muestran las curvas disponibles durante las épocas y no sustituyen una evaluación sobre un conjunto de prueba independiente.

### Precisión

![Precisión por época para los modelos seleccionados](docs/metricas/precision.png)

### Recall

![Recall por época para los modelos seleccionados](docs/metricas/recall.png)

### mAP50-95

![mAP50-95 por época para los modelos seleccionados](docs/metricas/map50_95.png)

Los entrenamientos pueden diferir en modelo base, cantidad de datos, partición del dataset y parámetros. Consulta el `args.yaml` de cada ejecución antes de interpretar las curvas como una comparación directa.

## Datos y reproducibilidad

`ppe_data.yaml` describe las clases y rutas relativas del dataset. El dataset no se distribuye con este repositorio; debe obtenerse por separado y colocarse con la estructura esperada por el archivo de configuración.

Como referencia de procedencia, algunos modelos se entrenaron usando como base el [Construction Site Safety Image Dataset Roboflow](https://www.kaggle.com/datasets/snehilsanyal/construction-site-safety-image-dataset-roboflow), publicado en Kaggle por Snehil Sanyal. Posteriormente, al dataset general del proyecto se le añadieron imágenes propias. Por ello, no se afirma que el dataset usado en cada entrenamiento sea idéntico al publicado en Kaggle.

Los archivos `args.yaml` registran parámetros de las ejecuciones, pero no garantizan por sí solos la reproducción exacta sin el dataset, las versiones de dependencias y el entorno de hardware originales.

## Limitaciones

- El dataset de entrenamiento no está incluido.
- `requirements.txt` no fija versiones exactas de dependencias.
- La ejecución de modelos `.engine` depende de versiones compatibles de TensorRT, CUDA y drivers.
- Los resultados dependen del dataset, la configuración, las dependencias y el hardware.

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE).

La licencia del repositorio no sustituye las condiciones de uso de datasets, modelos preentrenados, dependencias u otros recursos de terceros.

---

**Desarrollado por Johann Osses.**