# Detección de neumonía en radiografías de tórax con redes neuronales

Proyecto final del curso **Redes Neuronales Artificiales**. Ingeniería de Sistemas, UFPSO, 2026-2.
**Integrantes:** Andrés Ballesteros · Santiago Quintero · Angel Urrego

Este proyecto entrena una **red neuronal convolucional** que clasifica una radiografía de tórax como **NORMAL** o **COMPATIBLE CON NEUMONÍA**.
También genera un mapa **Grad-CAM** que muestra en qué zona de la imagen se fijó el modelo para decidir.

> ⚠️ Es un prototipo académico. \*\*No\*\* constituye diagnóstico médico ni reemplaza la valoración de un profesional.

\---

## 📌 ¿Qué quieres hacer?

|Quiero…|Usa este cuaderno|¿Necesita GPU?|Tiempo|
|-|-|-|-|
|**Probar el modelo** con mis propias radiografías|[`Demo\_Probar\_Radiografias.ipynb`](notebooks/Demo_Probar_Radiografias.ipynb)|No|\~1 min|
|**Entrenar todo desde cero** y reproducir los resultados|[`Proyecto\_Final\_Deteccion\_Neumonia.ipynb`](notebooks/Proyecto_Final_Deteccion_Neumonia.ipynb)|Sí (T4)|70–90 min|
|**Ver los resultados** sin ejecutar nada|Carpetas [`results/`](results/) y [`figures/`](figures/)|—|—|

Los dos cuadernos se ejecutan en **Google Colab**, gratis y desde el navegador. No hay que instalar nada en tu computador.

\---

## ▶️ Opción 1: Probar el modelo con radiografías (lo más rápido)

### Paso 1. Conseguir el modelo entrenado

El modelo pesa unos 100 MB, así que no está en GitHub. Descárgalo de aquí:

👉 [**Descargar el modelo (Google Drive)**](PEGAR_AQUI_EL_ENLACE)

Son dos archivos: **`modelo\_final.keras`** y **`config\_modelo.json`**.

### Paso 2. Subir el modelo a tu Google Drive

1. Abre [drive.google.com](https://drive.google.com) y entra a **Mi unidad**.
2. Crea la carpeta **`neumonia\_cnn\_outputs`** y, dentro de ella, la carpeta **`models`**.
3. Sube los dos archivos a esa carpeta. Debe quedar así:

```
   Mi unidad/
   └── neumonia\_cnn\_outputs/
       └── models/
           ├── modelo\_final.keras
           └── config\_modelo.json
   ```

### Paso 3. Abrir la demo en Colab

1. Entra a [colab.research.google.com](https://colab.research.google.com).
2. Ve a **Archivo → Abrir cuaderno → pestaña GitHub**, pega el enlace de este repositorio y elige **`Demo\_Probar\_Radiografias.ipynb`**.
También puedes descargar el `.ipynb` y usar **Archivo → Subir cuaderno**.

### Paso 4. Ejecutar

1. Haz clic en **Entorno de ejecución → Ejecutar todas**.
2. Cuando lo pida, **conecta tu Google Drive** y acepta los permisos.
3. Debe aparecer el mensaje: `Modelo cargado: resnet50\_conv4\_conv5 · umbral 0.561`.

### Paso 5. Subir las radiografías

1. Pulsa el botón **"Elegir archivos"** y selecciona una o varias radiografías **frontales** de tórax en formato **JPG o PNG**.
2. Para cada imagen verás:

   * **El resultado:** NORMAL o COMPATIBLE CON NEUMONÍA.
   * **La puntuación:** un número de 0 a 1. Si supera el **umbral (0,561)**, el modelo dice neumonía.
   * **El mapa Grad-CAM:** las zonas rojas son las que más influyeron en la decisión.

### ¿No tienes radiografías?

Descarga algunas de la carpeta `test` del [dataset de Kaggle](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia).
En la pestaña *Data* entra a `chest\_xray → test → NORMAL` o `PNEUMONIA` y descarga cualquier imagen.
Esas imágenes el modelo **nunca las vio** durante el entrenamiento.

\---

## Opción 2: Entrenar el modelo desde cero

### Antes de empezar

* Una cuenta de **Google**, para usar Colab y Drive, con al menos **2 GB libres** en Drive.
* Una cuenta de **Kaggle**, para descargar el dataset.

### Paso 1. Crear el token de Kaggle

1. Entra a [kaggle.com](https://www.kaggle.com) y haz clic en tu foto → **Settings**.
2. En la sección **API Tokens**, pulsa **Generate New Token** y copia el token (empieza por `KGAT\_`).

### Paso 2. Abrir el cuaderno de entrenamiento

Abre **`Proyecto\_Final\_Deteccion\_Neumonia.ipynb`** en Colab, igual que en la Opción 1, paso 3.

### Paso 3. Activar la GPU

Ve a **Entorno de ejecución → Cambiar tipo de entorno de ejecución → GPU T4 → Guardar**.

### Paso 4. Guardar el token en Colab

1. En la barra izquierda de Colab, haz clic en la **llave (Secrets)**.
2. Pulsa **+ Agregar nuevo secreto**:

   * **Nombre:** `KAGGLE\_API\_TOKEN`
   * **Valor:** pega tu token
3. Activa el interruptor **"Acceso al cuaderno"**.

### Paso 5. Ejecutar

1. Ve a **Entorno de ejecución → Ejecutar todas** y conecta Google Drive cuando lo pida.
2. Espera entre **70 y 90 minutos**. Deja la pestaña abierta y que el computador no se suspenda.
3. En la **sección 12** el cuaderno te pide subir una radiografía de prueba. Sube cualquiera para que continúe.

**¿Poco tiempo de GPU?** En la segunda celda de código (`CONFIG`) cambia a `False` las opciones `"run\_resnet50\_conv4"` y `"run\_densenet121"`.
Así se entrena solo un modelo y tarda unos 25 minutos.

### Paso 6. Ver los resultados

Todo queda en tu Drive, en **`Mi unidad/neumonia\_cnn\_outputs/`**:

|Carpeta|Contenido|
|-|-|
|`models/`|**El modelo entrenado** (`modelo\_final.keras` + `config\_modelo.json`) y uno por cada experimento|
|`results/`|Métricas y tablas. Empieza por **`resumen\_final.md`**|
|`figures/`|Todas las gráficas|
|`data/`|La partición usada (`train.csv`, `val.csv`, `test.csv`) y radiografías de ejemplo|

\---

## Resultados

Evaluación en **624 radiografías de prueba** que el modelo nunca vio. El umbral se eligió con el conjunto de validación.

|Modelo|Exactitud|Sensibilidad|Especificidad|F1|AUC|
|-|-|-|-|-|-|
|Clase mayoritaria (siempre "neumonía")|62,5 %|100 %|0,0 %|0,769|—|
|Regresión logística (píxeles)|78,5 %|98,2 %|45,7 %|0,851|0,912|
|MLP (red densa sobre píxeles)|81,4 %|95,1 %|58,5 %|0,865|0,911|
|ResNet50 (ajuste de conv5)|90,7 %|97,9 %|78,6 %|0,929|0,971|
|**ResNet50 (ajuste de conv4 + conv5) modelo final**|**91,7 %**|**97,7 %**|**81,6 %**|**0,936**|**0,972**|
|DenseNet121 (ajuste de conv5)|84,0 %|99,0 %|59,0 %|0,885|0,968|

**Modelo final:** de 390 neumonías detecta **381**; de 234 radiografías normales reconoce **191** como normales.

**Cómo leer las métricas:**

* **Sensibilidad:** de las neumonías reales, cuántas detecta.
* **Especificidad:** de las normales reales, cuántas reconoce.
* **AUC:** qué tan bien separa las dos clases (1 es perfecto y 0,5 es azar).

Intervalos de confianza del 95 %:

* Sensibilidad: 96,1 %–99,0 %
* Especificidad: 76,7 %–86,2 %
* AUC: 0,958–0,983

|Matriz de confusión|Grad-CAM: ¿dónde mira el modelo?|
|-|-|
|!\[Matriz de confusión](figures/matriz\_confusion\_final.png)|!\[Grad-CAM](figures/gradcam\_ejemplos.png)|

!\[Curvas de aprendizaje del modelo final](figures/curvas\_resnet50\_conv4\_conv5.png)

El detalle completo está en [`results/resumen\_final.md`](results/resumen_final.md).

\---

## ¿Cómo funciona?

1. **Datos:** 5.856 radiografías de niños de 1 a 5 años, del dataset [*Chest X-Ray Images (Pneumonia)*](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia) (Kermany et al., 2018).
2. **Limpieza:** se eliminaron 26 imágenes duplicadas y 453 imágenes de 170 pacientes que también estaban en el conjunto de prueba.
3. **Partición por paciente:** un mismo niño nunca queda en dos grupos. Entrenamiento 3.815 · validación 938 · prueba 624.
4. **Líneas base:** regresión logística y un **MLP**, para comparar.
5. **Ajuste de hiperparámetros:** se probaron 12 combinaciones de neuronas, dropout y tasa de aprendizaje.
6. **Modelos profundos:** ResNet50 y DenseNet121, **preentrenadas en ImageNet** (transferencia de aprendizaje), entrenadas en 2 fases:

   * primero solo las capas nuevas;
   * después un ajuste fino de los últimos bloques con una tasa 100 veces menor.
7. **Selección:** se eligió el modelo con mejor AUC de **validación**.
8. **Explicabilidad:** Grad-CAM, análisis de errores, prueba de bordes tapados y calibración.

**Arquitectura del modelo final:**

```
Radiografía 224×224 → ResNet50 (ImageNet) → GlobalAveragePooling → Dropout 0,3
→ Dense 256 (ReLU, L2) → Dropout 0,3 → Dense 1 (sigmoide) → puntuación de neumonía
```

Pérdida: entropía cruzada binaria con pesos de clase · Optimizador: Adam · Regularización: Dropout, L2, aumento de datos y EarlyStopping.

\---



Estructura del repositorio

```
├── README.md
├── requirements.txt
├── notebooks/
│   ├── Proyecto\_Final\_Deteccion\_Neumonia.ipynb   ← entrenamiento completo
│   └── Demo\_Probar\_Radiografias.ipynb            ← probar el modelo con imágenes nuevas
├── results/                                      ← métricas, tablas, historiales de entrenamiento
└── figures/                                      ← gráficas (EDA, curvas, matrices, Grad-CAM)
```

\---

## Problemas frecuentes

|Problema|Solución|
|-|-|
|`No se encontró …/config\_modelo.json`|El modelo no está en `Mi unidad/neumonia\_cnn\_outputs/models/`. Revisa el paso 2 de la Opción 1|
|Error 401 de Kaggle|El secreto debe llamarse exactamente `KAGGLE\_API\_TOKEN` y tener activado "Acceso al cuaderno"|
|`ResourceExhausted` (memoria)|En `CONFIG`, cambia `"batch\_size": 32` por `16`|
|"No se puede conectar a una GPU"|Se acabó la cuota gratis de Colab. Intenta más tarde o con otra cuenta|
|Colab se desconectó|Vuelve a ejecutar todo. Los resultados salen casi iguales porque la semilla está fija (42)|
|La imagen es `.dcm` (DICOM)|Conviértela antes a PNG o JPG|
|El modelo falla con una radiografía de adulto|Es esperable: se entrenó solo con niños de 1 a 5 años de un hospital|

\---

## Tecnologías

Python 3 · TensorFlow / Keras · scikit-learn · pandas · NumPy · Matplotlib · Google Colab (GPU T4) · kagglehub

## &#x20;Referencias principales

* Kermany, D. S., et al. (2018). Identifying medical diagnoses and treatable diseases by image-based deep learning. *Cell, 172*(5), 1122–1131.
* He, K., Zhang, X., Ren, S., \& Sun, J. (2016). Deep residual learning for image recognition. *CVPR*, 770–778.
* Huang, G., Liu, Z., van der Maaten, L., \& Weinberger, K. Q. (2017). Densely connected convolutional networks. *CVPR*, 4700–4708.
* Selvaraju, R. R., et al. (2017). Grad-CAM: Visual explanations from deep networks via gradient-based localization. *ICCV*, 618–626.
* Zech, J. R., et al. (2018). Variable generalization performance of a deep learning model to detect pneumonia in chest radiographs. *PLOS Medicine, 15*(11), e1002683.

