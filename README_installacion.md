Instalación en Windows (PowerShell)
-----------------------------------

Requisitos:

- Python 3.11 o posterior para las versiones recientes de PyTorch.
- Para inferencia CUDA: una GPU NVIDIA con driver compatible.

1) Abre PowerShell en la carpeta raíz del proyecto. No se requieren permisos de
administrador para crear el entorno virtual.

2) Crea y activa el entorno:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Si PowerShell bloquea la activación por la política de ejecución, puedes usar
el intérprete del entorno directamente como
`.\.venv\Scripts\python.exe`, sin cambiar la política global del sistema.

3) Actualiza las herramientas e instala las dependencias del proyecto:

```powershell
python -m pip install --upgrade pip wheel
python -m pip install -r requirements.txt
```

`requirements.txt` declara `torch` y `torchvision` sin fijar una variante CUDA;
por tanto, este paso puede instalar PyTorch CPU desde PyPI. Para usar GPU,
instala la build CUDA después, en el mismo entorno:

```powershell
python -m pip install --force-reinstall torch torchvision --index-url https://download.pytorch.org/whl/cu132
```

`cu132` es la variante que funcionó en el equipo de desarrollo con su GPU y
driver. Para otros equipos, verifica primero la compatibilidad y usa la opción
que indique el [selector oficial de instalación de PyTorch](https://pytorch.org/get-started/locally/).
No deduzcas la variante únicamente del número que muestra `nvidia-smi`.

Comprueba que el mismo entorno ve CUDA antes de ejecutar la aplicación:

```powershell
python -c "import torch; print('PyTorch:', torch.__version__); print('CUDA disponible:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'no detectada')"
```

Se espera `CUDA disponible: True` y el nombre de la GPU. Si aparece `False` o
`+cpu` en la versión de PyTorch, el dashboard ejecutará la inferencia en CPU;
revisa el driver, la instalación y que estés usando la `.venv` correcta.

Para un equipo sin GPU NVIDIA, omite la instalación CUDA y usa la variante CPU.

Notas adicionales:

- ultralytics: la librería puede requerir dependencias opcionales como `tensorboard`, `matplotlib` o `seaborn` si se usan funciones concretas; el archivo `requirements.txt` incluye la dependencia principal.

- TensorRT / .engine: Si quieres usar TensorRT (`.engine`) en Windows necesitarás instalar TensorRT y sus bindings (no distribuidos via pip usualmente). La ejecución de modelos `.engine` puede requerir que el runtime de TensorRT y las librerías CUDA estén presentes. Consultar la documentación de NVIDIA para instalación.

- ONNX / onnxruntime: si vas a usar ONNX, `onnx` y `onnxruntime` están incluidos.

- Si falta algún paquete al ejecutar el dashboard, ejecuta `pip install <paquete>` desde el entorno y luego puedes añadirlo a `requirements.txt` con `pip freeze > requirements.txt` si quieres congelar versiones.

Cómo ejecutar desde Python:

```powershell
# Ejecutar dashboard
python dashboard.py
```

Deja desmarcada la opción **Forzar CPU** si quieres que el dashboard use la GPU
detectada. Al cargar un modelo `.pt`, el indicador del dashboard debe mostrar
`GPU (cuda:0)`. Si se fuerza CPU, PyTorch no tiene CUDA disponible o falla el
traslado del modelo, la inferencia se ejecutará en CPU.

Extracción de dependencias exactas
---------------------------------
Si quieres un `requirements.txt` reproducible con versiones concretas, instala todas las dependencias en un entorno limpio y luego ejecuta:

```powershell
pip freeze > requirements.txt
```

Esto fijará versiones instaladas en ese entorno. Ten presente que el resultado
puede reflejar la build CPU o CUDA instalada; no uses un `pip freeze` generado
en un entorno CPU como receta para instalar CUDA en otros equipos.
