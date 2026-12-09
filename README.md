# ads-data-course

Notebooks de clase y trabajo práctico integrador de Machine Learning en Ads (UBA).

## Trabajo práctico integrador de pCTR

Explorar features, comparar modelos con cortes temporales y justificar qué
señales usar para predecir la probabilidad de clic.

1. **Conseguir los archivos.** Clonar el repo o [descargar y descomprimir el ZIP de main](https://github.com/sgduran/ads-data-course/archive/refs/heads/main.zip).
   Descargar [`taobao-tp-v1.parquet`](https://github.com/sgduran/ads-data-course/releases/download/tp-v1/taobao-tp-v1.parquet)
   (42,59 MB) y guardarlo en `notebooks/`, al lado del
   [notebook del TP](notebooks/tp_integrador_pctr.ipynb).
2. **Preparar el entorno.** Abrir una terminal en la carpeta del repo que contiene
   `requirements-tp.txt`. Con Python 3.12, ejecutar estos comandos en macOS o Linux.

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   python -m pip install -r requirements-tp.txt
   ```

   En Windows (PowerShell), reemplazar la línea de activación (la segunda línea)
   por `.\.venv\Scripts\Activate.ps1`.

4. **Empezar el TP desde el notebook.** Abrir el notebook en Jupyter o VS Code
   con el kernel de `.venv` y usar `notebooks/` como directorio de trabajo.
   Ejecutar las secciones 1 a 3 y empezar a escribir código en la sección 4.
   La consigna completa está al principio del notebook.
5. **Para la entrega.** Entregar el notebook ejecutado, con el código y las
   salidas guardadas. Escribir las conclusiones en la sección 5 o adjuntarlas
   en un PDF o Word opcional referenciado desde esa sección.

<details>
<summary>Comprobación opcional del baseline desde la terminal</summary>

Con el entorno activado y el Parquet en `notebooks/`, ejecutar desde la raíz del repo.

```bash
python scripts/run_notebook.py tp_integrador_pctr.ipynb
```

</details>

Datos adaptados de [Ad Display/Click Data on Taobao.com](https://tianchi.aliyun.com/dataset/56)
de Alibaba/Tianchi, distribuidos bajo [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Material de clases

- [01 · Exploración de impresiones y clics de Taobao](notebooks/01_explore_taobao_ads.ipynb)
- [02 · Training and evaluating pCTR](notebooks/02_train_pctr_taobao.ipynb)
- [03 · Embeddings for text, computer vision, and multimodal models](notebooks/03_embeddings_text_vision_multimodal.ipynb)

### Preparación de los notebooks 01 y 02

Con Python 3.12, ejecutar desde la raíz del repo.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python download_data.py
```

La descarga requiere acceso HTTPS a `huggingface.co` y a sus destinos de
archivos bajo `*.hf.co`. No requiere una cuenta de Hugging Face.
El script comprueba los SHA-256 de los tres CSV y reutiliza archivos válidos.
Los datos ocupan aproximadamente 1,1 GB y están excluidos de Git.

#### Datos

[Ad Display/Click Data on Taobao.com](https://tianchi.aliyun.com/dataset/56),
Alibaba/Tianchi. Los datos están licenciados bajo CC BY-NC-SA 4.0.
La descarga usa una revisión fija de una copia pública en Hugging Face.
Los detalles figuran en [`download_data.py`](download_data.py).

### 01 · Exploración de impresiones y clics de Taobao

Con el entorno activado y los CSV descargados, ejecutar desde la raíz del repo.

```bash
python scripts/run_notebook.py 01_explore_taobao_ads.ipynb
```

El notebook completo requiere alrededor de 6 GB de memoria libre. Para
abrirlo de forma interactiva, usar `notebooks/` como directorio de trabajo.
El ejecutor configura esa ruta automáticamente y guarda las salidas al
completar todas las celdas.

Validado en el entorno en la nube el 25 de octubre de 2026: los tres CSV
pasaron la comprobación SHA-256 y las 30 celdas se ejecutaron con el conjunto
completo. El notebook contiene las salidas de esa ejecución (26.557.961
impresiones, 1.366.056 clics; CTR del 5,14%).

### 02 · Training and evaluating pCTR

[`notebooks/02_train_pctr_taobao.ipynb`](notebooks/02_train_pctr_taobao.ipynb)
continúa la exploración con una clasificación binaria de clics. Reutiliza los
CSV y la limpieza de nombres/joins; no necesita ejecutar el notebook 01.

Con el entorno activado y los CSV descargados, ejecutar desde la raíz del repo.

```bash
OPENBLAS_NUM_THREADS=4 OMP_NUM_THREADS=4 python scripts/run_notebook.py 02_train_pctr_taobao.ipynb
```

El ejecutor mantiene como opción por defecto el notebook 01. Para ejecutar
interactivamente el segundo, usar el kernel del entorno `.venv` y trabajar
desde `notebooks/`.

- Muestra Bernoulli reproducible del **5% de impresiones**, semilla 42, leída
  por bloques. No balancea clases ni altera deliberadamente el CTR de evaluación.
  `SAMPLE_FRACTION=0.01` reduce el uso de memoria; `1.0` usa el dataset completo
  y requiere bastante más memoria y tiempo. La muestra no conserva historiales
  completos ni bloques de anuncios por usuario.
- Train: **6–10 de mayo**; validación: **11–12**; test: **13**, hora de China.
- Baseline constante, regresión logística y LightGBM (CPU, cuatro threads).
  `RUN_LIGHTGBM=False` permite omitir el tercer modelo.
- Selección por logloss y umbrales por F1 de validación; test reservado para
  accuracy, precision, recall, F1, ROC-AUC, PR-AUC (average precision) y logloss.
- Curvas ROC/PR, efecto del umbral, calibración y diagnóstico por segmentos.

La preparación se ajusta solo con train. Los IDs y agregados de clics no son
features. Los metadatos de usuario/anuncio carecen de fecha de vigencia:
se explicita el supuesto de disponibilidad previa, sin afirmar que el dataset
permita demostrarlo. Los resultados son predictivos y no causales.

#### Resultado guardado del notebook 02

Ejecución con la muestra del 5%: 1.327.227 impresiones; 831.179 para train,
330.705 para validación y 165.343 para test. La tabla unida ocupa unos 81 MB y
la matriz dispersa de entrenamiento unos 96 MB (252 features transformadas);
el proceso también necesita memoria para lectura, copias y modelos.

| Modelo | ROC-AUC test | AP test | Logloss test |
|---|---:|---:|---:|
| Constante | 0,50000 | 0,04998 | 0,19850 |
| Logística | 0,54823 | 0,05848 | 0,19785 |
| LightGBM | 0,54721 | 0,05860 | 0,19787 |

LightGBM fue seleccionado por validación, aunque la logística obtiene una
logloss de test apenas menor. La selección quedó fijada antes de evaluar en test.
A umbral 0,5 los tres modelos tienen aproximadamente 95% de accuracy y recall
cero. El notebook muestra el cambio al elegir umbrales con validación y analiza
la sobreestimación del CTR para anuncios nuevos en la muestra.

### 03 · Embeddings for text, computer vision, and multimodal models

[Notebook de la Clase 4](notebooks/03_embeddings_text_vision_multimodal.ipynb).
Usa geometría, ResNet-18, GTE-small y CLIP para explorar representaciones
preentrenadas. Cierra con una tabla de features para pCTR a partir de posts
ficticios de Reddit. Se puede ejecutar por separado, sin los CSV de Taobao.

Estos comandos se ejecutan desde la raíz del repositorio con Python 3.12.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-embeddings.txt
python scripts/run_notebook.py 03_embeddings_text_vision_multimodal.ipynb
```

La ejecución por defecto usa las fotos, los mapas de activación y los
embeddings reales incluidos. Después de instalar las dependencias no requiere
conexión ni descargas de pesos.
[Créditos y licencias de las imágenes](notebooks/embeddings_assets/images/ATTRIBUTION.md).

#### Inferencia opcional en CPU

Para codificar ejemplos nuevos, instalar PyTorch, torchvision y Transformers.
Los comandos eligen paquetes de CPU en Linux. En macOS, instalar las mismas
versiones de torch y torchvision desde PyPI omitiendo la opción `--index-url`.

```bash
python -m pip install --index-url https://download.pytorch.org/whl/cpu \
  torch==2.7.1 torchvision==0.22.1
python -m pip install transformers==4.56.2
CLASS4_LIVE_MODELS=1 python scripts/run_notebook.py 03_embeddings_text_vision_multimodal.ipynb
```

La primera ejecución con inferencia descarga unos 720 MB de pesos
preentrenados (47 MB de ResNet-18, 67 MB de GTE-small y 605 MB de CLIP ViT-B/32).
Para trabajar de forma interactiva, abrir el notebook con el kernel del
entorno de Python 3.12. Definir `CLASS4_LIVE_MODELS=1` antes de iniciar el
kernel si se quieren ejecutar los modelos.
