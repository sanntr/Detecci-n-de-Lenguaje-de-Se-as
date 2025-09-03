# Detección de Lenguaje de Señas en## 📋 Requisitos Previos

- Python 3.x (compatible con Python 3.10)
- TensorFlow 2.x
- OpenCV
- TensorFlow Object Detection API
- Numpy
- Pandas
- Protobuf
- LabelImg (para etiquetado de imágenes, funciona correctamente con Python 3.10)

### Versiones Recomendadas y Compatibilidad
- Python: 
  - Para el proyecto general: Compatible con versiones más recientes de Python
  - Para LabelImg: Se recomienda usar Python 3.10.x (⚠️ LabelImg puede presentar problemas en versiones más nuevas de Python)
- TensorFlow: 2.x
- LabelImg: última versión estable

⚠️ **Nota Importante sobre Compatibilidad**:
* El proyecto principal (detección y entrenamiento) funciona correctamente en versiones más modernas de Python
* Sin embargo, LabelImg tiene limitaciones de compatibilidad y funciona mejor con Python 3.10.x
* Se recomienda mantener un entorno virtual específico con Python 3.10 para el etiquetado de imágenes si planeas usar LabelImgeal

Este proyecto implementa un sistema de reconocimiento de lenguaje de señas en tiempo real utilizando TensorFlow Object Detection API y técnicas de visión por computadora.

## Características

- Detección en tiempo real usando la cámara web
- Reconocimiento de señas básicas (actualmente implementadas):
  - 👋 Hola
  - ❤️ Te amo
  - 🍽️ Comida/Comer
  - 👫 Esposo/Esposa
- Interfaz visual con detección en tiempo real
- Modelo optimizado para rendimiento en CPU
- Sistema expandible para más señas

## 🔄 Escalabilidad del Proyecto

El sistema está diseñado para ser fácilmente expandible a más señas. Para añadir nuevas señas al sistema:

1. **Modificar `label_map.pbtxt`** (en `Tensorflow/workspace/annotations/`):
   ```text
   item {
       name: 'nueva_seña'
       id: 5  # Incrementar el ID para cada nueva seña
   }
   ```

2. **Recolectar Imágenes**:
   - Crear nueva carpeta en `Tensorflow/workspace/images/collectedimages/`
   - Recopilar 15-20 imágenes mínimo por seña
   - Distribuir 80% para entrenamiento y 20% para pruebas

3. **Etiquetar Nuevas Imágenes**:
   - Usar LabelImg para etiquetar las nuevas imágenes
   - Guardar en formato PASCAL VOC XML

4. **Regenerar TFRecords**:
   - Actualizar los archivos train.record y test.record
   - Usar el script `generate_tfrecord.py`

5. **Reentrenar el Modelo**:
   - Actualizar num_classes en el archivo de configuración
   - Ejecutar el entrenamiento con las nuevas clases

El modelo puede manejar docenas de señas diferentes, solo limitado por:
- Cantidad de memoria disponible
- Tiempo de procesamiento deseado
- Calidad y cantidad de datos de entrenamiento

## Estructura del Proyecto

```
RealTimeDetectionObjectSignLengue/
├── script.py                    # Script principal para detección en tiempo real
├── chekpoint.py                # Script para manejar checkpoints del modelo
└── Tensorflow/
    ├── models/                 # Modelos de TensorFlow
    ├── scripts/
    │   └── generate_tfrecord.py # Script para generar archivos TFRecord
    └── workspace/
        ├── annotations/        # Archivos de anotaciones y mapeo de etiquetas
        ├── images/            # Imágenes de entrenamiento y prueba
        │   ├── train/        # Conjunto de datos de entrenamiento
        │   ├── test/         # Conjunto de datos de prueba
        │   └── collectedimages/ # Imágenes recolectadas por categoría
        └── models/           # Modelos entrenados
            └── my_ssd_mobnet/ # Modelo SSD MobileNet personalizado
```

## 📋 Requisitos Previos

- Python 3.x
- TensorFlow 2.x
- OpenCV
- TensorFlow Object Detection API
- Numpy
- Pandas
- Protobuf

## Instalación

1. Clonar el repositorio:
```bash
git clone https://github.com/sanntr/RealTimeDetectionObjectSignLengue.git
cd RealTimeDetectionObjectSignLengue
```

2. Instalar dependencias:
```bash
# Asegúrate de tener Python 3.10 instalado para LAbelImg
python --version  

# Instalar dependencias principales
pip install tensorflow opencv-python numpy pandas protobuf wget

# Instalar LabelImg
pip install labelImg

# Verificar la instalación de LabelImg
labelImg
```

Si tienes problemas con LabelImg en Windows, puedes instalarlo también usando:
```bash
pip install pyqt5
pip install lxml
pip install labelImg
```

3. Instalar TensorFlow Object Detection API:
```bash
python script.py
```

## 🚀 Uso

1. **Entrenamiento del Modelo**
   ```bash
   python script.py
   ```
   Este script configura el entorno y prepara los datos para el entrenamiento.

2. **Detección en Tiempo Real**
   ```bash
   python chekpoint.py
   ```
   Este comando iniciará la detección en tiempo real usando tu cámara web.
   - Presiona 'q' para salir de la aplicación

## 📊 Dataset y Etiquetado

### Herramienta de Etiquetado
El proyecto utiliza [LabelImg](https://github.com/tzutalin/labelImg) para el etiquetado de las imágenes. LabelImg es una herramienta gráfica para anotar imágenes que:
- Genera archivos XML en formato PASCAL VOC
- Permite dibujar bounding boxes alrededor de las señas
- Facilita el etiquetado de múltiples clases
- Soporta atajos de teclado para un etiquetado más rápido

### Proceso de Etiquetado
1. Captura de imágenes de las señas
2. Uso de LabelImg para crear bounding boxes
3. Etiquetado con las clases correspondientes
4. Generación automática de archivos XML

### Contenido del Dataset:
- Más de 80 imágenes de entrenamiento
- 20+ imágenes de prueba
- 4 categorías de señas
- Anotaciones en formato XML (Pascal VOC)

### Distribución de Imágenes:
- **Entrenamiento**: ~80% del dataset
- **Prueba**: ~20% del dataset

### Formato de Anotaciones
Los archivos XML contienen:
- Coordenadas de los bounding boxes
- Etiquetas de clase
- Dimensiones de la imagen
- Información de la ruta de la imagen

## Modelo

El proyecto utiliza una arquitectura SSD MobileNet adaptada para la detección de señas. El modelo ha sido entrenado con el conjunto de datos personalizado de señas.


