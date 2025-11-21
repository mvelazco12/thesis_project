Descripción

Este proyecto implementa un sistema de detección temprana de la plaga Thrips en limón Tahití mediante visión por computadora.
La aplicación móvil captura o carga una imagen del fruto, la envía al servidor y recibe la inferencia de un modelo entrenado con YOLOv5.


⚙️ Tecnologías utilizadas

Frontend (móvil):

React Native 

Cámara nativa del dispositivo

Cliente HTTP para consultas a la API

Backend (servidor):

Flask (Python)

YOLOv5

AWS EC2 

Torch y OpenCV


🚀 Cómo ejecutar el backend

Clonar el repositorio:

git clone https://github.com/mvelazco12/thesis_project.git



Instalar dependencias:

pip install -r requirements.txt


Ejecutar la API:

python app.py


La API quedará disponible en:

http://localhost:5000/predict

🧪 Endpoint principal
POST /predict

Envía una imagen y recibe la detección.

Ejemplo en Python:

import requests

url = "http://tu-servidor-aws/predict"
files = {"image": open("limon.jpg", "rb")}
res = requests.post(url, files=files)

print(res.json())


Respuesta esperada:

{
  "detections": [
    {
      "class": "thrips",
    }
  ]
}



📱 Funcionalidades de la App

Captura de imagen con cámara.

Selección desde galería.

Envío de imagen al backend.

Visualización de detecciones y confidence scores.

Indicaciones de calidad de captura.

🧩 Limitaciones

El conjunto de datos es reducido, lo cual afecta la generalización.

Puede haber falsos positivos en zonas de fondo.

Requiere internet para inferencia.
