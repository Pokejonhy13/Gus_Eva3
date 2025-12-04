# Paquexpress - Evaluación 3

Proyecto de ejemplo para gestión de entregas de paquetes con evidencia de foto y ubicación GPS.

Incluye:
- Backend REST API con FastAPI + MySQL.
- Aplicación móvil/web Flutter para agentes repartidores.
- Script SQL de creación de base de datos.

## 1. Requisitos

- Python 3.10+
- MySQL 8+
- Node/Flutter SDK 3.x
- Git
- Postman (opcional para pruebas de API)

---

## 2. Backend (FastAPI)

Ruta del proyecto backend:

- `evaluacion3_api/`

### 2.1. Crear base de datos MySQL

En MySQL ejecuta el script "paquexpress_db.sql" para crear la base de datos y las tablas correspondientes.

### 2.2. Configurar conexión a la base de datos

Configura la conexión a la BD en `evaluacion3_api/app/database/connection.py` (usuario, contraseña, host, puerto).

### 2.3. Crear entorno virtual e instalar dependencias

cd evaluacion3
cd evaluacion3_api

python -m venv venv

Windows
venv\Scripts\activate

Linux/Mac
source venv/bin/activate

pip install -r requirements.txt

El archivo `requirements.txt` (incluido en el proyecto) te va a instalar las siguientes dependencias: 

fastapi
uvicorn[standard]
sqlalchemy
mysql-connector-python
passlib
python-jose[cryptography]
python-multipart
requests
pydantic[email]

### 2.4. Ejecutar la API

cd evaluacion3_api
venv\Scripts\activate
uvicorn main:app --reload

La documentación Swagger queda en:

- `http://localhost:8000/docs`

---

## 3. Flutter App (Agente repartidor)

Ruta del proyecto Flutter:

- `evaluacion3_flutter/`

### 3.1. Obtener dependencias

cd evaluacion3
cd evaluacion3_flutter
flutter pub get

Asegúrate de que `pubspec.yaml` incluya las dependencias principales (http, provider, geolocator, image_picker, flutter_map, etc.), ya las incluye pero corrobora eso. 

### 3.2. Configurar URL de la API

En `lib/constants.dart`:

const String API_BASE_URL = "http://localhost:8000"; // Web / Desktop
// o para emulador Android:
// const String API_BASE_URL = "http://10.0.2.2:8000";


### 3.3. Ejecutar la app

- Para escritorio:

flutter run
elije 1 o 2 si quieres que se compile en windows o en web

- Para Android:

flutter run -d emulator-XXXX

---

## 4. Flujo de pruebas con Postman

Opcionalmente puedes probar la API con Postman:

1. Registrar un agente (la app tiene interfaz para registrar, pero es opcional esto)

POST http://localhost:8000/auth/register
Content-Type: application/json

{
"nombre": "Ivan Taid Ruiz Alcaraz",
"email": "ivan@gmail.com",
"password": "ivantaid123"
}

2. Obtener token de acceso

POST http://localhost:8000/auth/login
Headers:
Content-Type: application/x-www-form-urlencoded

Body (x-www-form-urlencoded)
username=correo@ejemplo.com
password=contraseña
grant_type=cotnraseña (opcional)


Respuesta:

{
"access_token": "eyJhbGc...",
"token_type": "bearer"
}


3. Crear un paquete (ocuparas el token obtenido en el paso 2)

POST http://localhost:8000/paquetes/
Headers:
Authorization: Bearer TU_TOKEN
Content-Type: application/json

Body (raw, json)
(Es un ejemplo, puedes crear tu propio paquete)
{
"codigo": "PKG-001",
"descripcion": "Paquete de prueba",
"direccion_destino": "Av. Siempre Viva 123, Col. Centro, Querétaro",
"ciudad": "Querétaro",
"estado_region": "Querétaro",
"codigo_postal": "76000",
"nombre_destinatario": "Juan Pérez"
}


4. Asignar una entrega al agente

POST http://localhost:8000/entregas/
Headers:
Authorization: Bearer TU_TOKEN
Content-Type: application/json

{
"paquete_id": id del paquete,
"agente_id": id del agente,
"notas": "Texto de la entrega"
}


5. Consultar entregas asignadas

GET http://localhost:8000/entregas/asignadas
Authorization: Bearer TU_TOKEN


---

## 5. Uso de la aplicación Flutter

Flujo dentro de la app:

1. Iniciar sesión  
   - Pantalla de Login: ingresa email y contraseña registrados.  
   - Internamente llama a `/auth/login` usando `application/x-www-form-urlencoded` y guarda el `access_token` en `flutter_secure_storage`.

2. Ver entregas asignadas  
   - Desde `HomeScreen` pulsa “Ver entregas asignadas”.  
   - La app llama a `GET /entregas/asignadas` y muestra la lista de entregas pendientes para el agente.

3. Registrar entrega con evidencia  
   - Toca una entrega para abrir `EntregaDetailScreen`.  
   - Pasos:
     - Toma la foto de evidencia (cámara o selección según plataforma).
     - Opcional: escribe una descripción de la foto.
     - Pulsa “Obtener ubicación” para capturar latitud/longitud y ver el mini mapa (OpenStreetMap con `flutter_map`).
     - Pulsa “Paquete entregado”.

   - La app envía a la API:
     - Multipart con imagen (`file`).
     - Latitud y longitud.
     - Descripción opcional.
     - `entrega_id`.

   - El backend:
     - Guarda la imagen en `uploads/`.
     - Inserta un registro en `evidencias_entrega`.
     - Marca la entrega como `entregado` y llena `fecha_entregado`.

4. Verificación  
   - Puedes revisar en MySQL:
     - Tabla `entregas`: `estado = entregado`, `fecha_entregado` con timestamp.  
     - Tabla `evidencias_entrega`: registro con ruta de foto, descripción, lat/long.  
   - En el filesystem del backend: archivo dentro de `evaluacion3_api/uploads/`.

---

## 6. Estructura del repositorio

.
├── evaluacion3_api/ # Backend FastAPI
│ ├── app/
│ ├── main.py
│ ├── requirements.txt
│ └── uploads/ # Evidencias (no se versiona)
├── evaluacion3_flutter/ # App Flutter
│ ├── lib/
│ ├── pubspec.yaml
│ └── ...
├── database.sql # Script de creación de BD (opcional)
├── README.md
└── .gitignore