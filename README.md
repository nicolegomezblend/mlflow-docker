# 🚀 MLflow Tutorial con Docker y Docker Compose

Este proyecto demuestra cómo entrenar, versionar y desplegar un modelo de Machine Learning utilizando **MLflow**, **Docker** y **Docker Compose**, comparando dos escenarios:

- 🔹 Sin registro de modelos (sin MLflow Registry)
- 🔹 Con registro de modelos (MLflow Tracking Server)

El enfoque principal es construir un pipeline **reproducible**, **portable** y **aislado del entorno local**.

---

## 🎯 Objetivo del ejercicio

- Entrenar un modelo de clasificación con `scikit-learn`
- Guardar y servir el modelo con MLflow
- Usar Docker para asegurar reproducibilidad
- Usar Docker Compose para orquestar múltiples servicios
- Comparar ejecución con y sin MLflow Registry

---

## 🐳 ¿Por qué Docker?

- Evita conflictos de versiones de Python y dependencias
- Permite ejecutar el proyecto en cualquier sistema
- Asegura que entrenamiento y serving usen el mismo entorno
- Facilita el despliegue del modelo como API REST

---

## 📦 Requisitos

- Docker
- Docker Compose
- Git

No es necesario instalar Python ni MLflow localmente.

---

## 🔹 Ejecución SIN registro de modelos

En este escenario el modelo:
- Se entrena
- Se guarda localmente en disco
- Se sirve directamente sin versionado

### ▶ Ejecutar con Docker Compose

```bash
docker compose -f docker-compose-no-registry.yml up --build
Esto ejecuta:

Entrenamiento del modelo

Guardado del modelo en clf-model/

Serving del modelo en el puerto 1234

🧪 Probar el modelo
./predict.sh test.csv


O usando curl:

curl http://localhost:1234/invocations \
  -H 'Content-Type: text/csv' \
  --data-binary @test.csv

🔹 Ejecución CON registro de modelos (MLflow Registry)

En este escenario:

Se levanta un servidor MLflow

El modelo se entrena y se registra

Se versiona y se asigna el alias Staging

El modelo se sirve desde el registry

▶ Ejecutar con Docker Compose
docker compose up --build


Servicios incluidos:

server: MLflow Tracking Server (puerto 8000)

trainmodel: entrenamiento y registro del modelo

servemodel: serving del modelo registrado

🌐 MLflow UI

Accede desde el navegador:

http://localhost:8000


Desde la interfaz se pueden ver:

Experimentos

Métricas

Versiones del modelo

Aliases (Staging, Production)

🧪 Probar el modelo servido
./predict.sh test.csv

🛑 Detener los contenedores
docker compose down -v
