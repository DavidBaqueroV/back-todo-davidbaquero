📌 Descripción del Proyecto

Este repositorio contiene el Backend de la aplicación TODO.
Está desarrollado en Python, expone una API REST y se encuentra desplegado en Render.

El backend se encarga de la lógica del sistema y de la comunicación con la base de datos mediante variables de entorno.

🧰 Tecnologías Utilizadas

Python

API REST

Variables de entorno (.env)

Render (despliegue)

🗂️ Estructura del Proyecto
backend/
│
├── app.py
├── db.py
├── requirements.txt
├── .env
├── Procfile
├── runtime.txt
├── RENDER.md
└── README.md

⚙️ Requisitos Previos

Python 3.10 o superior

pip

Git

Entorno virtual (recomendado)

▶️ Instalación y Ejecución en Local
1️⃣ Clonar el repositorio
git clone https://github.com/tu-usuario/backend-todo.git

2️⃣ Acceder al proyecto
cd backend-todo

3️⃣ Crear entorno virtual (opcional pero recomendado)
python -m venv venv


Activar entorno virtual:

Windows:

venv\Scripts\activate


Linux / macOS:

source venv/bin/activate

4️⃣ Instalar dependencias
pip install -r requirements.txt

5️⃣ Configurar variables de entorno

Crear un archivo .env con las variables necesarias para la conexión a la base de datos y el servidor.

Ejemplo:

PORT=5000
DATABASE_URL=tu_url_de_base_de_datos

6️⃣ Ejecutar el servidor
python app.py


El backend quedará activo en:

http://localhost:5000

☁️ Despliegue en Render

El backend se encuentra desplegado en Render, utilizando:

Procfile para indicar el comando de ejecución

runtime.txt para definir la versión de Python

Variables de entorno configuradas desde Render

Render gestiona automáticamente:

Build

Deploy

Servidor en producción

📌 Estado del Proyecto

Backend funcional

API desplegada en producción

Conexión a base de datos mediante variables de entorno

📚 Información Final

Este proyecto fue desarrollado como práctica académica, con el objetivo de fortalecer habilidades en:

Desarrollo Full Stack

Frontend con React

Backend con Python

APIs REST

Despliegue en la nube

Uso de Git y GitHub
