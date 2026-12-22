# Examen teórico de Ingeniería de Modelos

**Máster en Inteligencia Artificial · Convocatoria ordinaria, diciembre de 2026**

- **Tiempo para completar el examen:** 3 horas.
- **No se permite el uso de ningún sistema de inteligencia artificial para realizar el examen.**
- Se permite usar la documentación que aportan los comandos ejecutados en una shell mediante opciones como `--help`, así como la documentación oficial de GitHub y Google Cloud.

## Prerrequisitos

Realiza un **fork** del [repositorio Git de la práctica](https://github.com/juanviz/mlops-exam-diciembre-2026-alumni) y posteriormente clona el repositorio en tu workstation:

```bash
git clone https://github.com/tuusuario/mlops-exam-diciembre-2026-alumni.git
```

> **Importante:** Añade como colaborador del fork del repositorio Git al usuario [juanviz](https://github.com/juanviz) para que pueda verificar toda la actividad en GitHub Actions.

## Teoría (4 puntos)

En el fichero **`test-modelos-dec-26-alumni.md`** se encuentra el test de **20 preguntas teóricas**, así como las instrucciones para completar correctamente dicho cuestionario.

> **NO OLVIDES SUBIR LOS CAMBIOS A DICHO FICHERO CON LAS RESPUESTAS CORRECTAS AL REPOSITORIO GIT.**

## Práctica (6 puntos)

Es muy importante que para la correcta ejecución de cada tarea compruebes:

- Realizar captura de pantalla siempre que se indique en cada ejercicio, añadir dicha captura a un documento en formato Word y enviarlo a [jvherrera@comillas.edu](mailto:jvherrera@comillas.edu).
- Habilitar las APIs de Google Cloud Platform necesarias.
- Asignar los permisos necesarios para que la *service account* de Google que uses en GitHub Actions pueda acceder a los diferentes servicios requeridos.
- Asignar las variables y secretos necesarios en GitHub Actions.

> **Antes de empezar la parte práctica:** verifica que no hay ningún contenedor corriendo en la workstation en los puertos usados por los contenedores que se deben crear durante el examen. Si los hay, elimínalos por completo.

### 1. Despliegue de API y web mediante Docker Compose en workstation local (2 puntos)

Desplegar los contenedores de API y web del modelo de predicción basado en el dataset **IRIS** mediante Docker Compose:

| Requisito | Valor |
| --- | --- |
| Nombre del contenedor API | `mlops-exam-api` |
| Nombre del contenedor web | `mlops-exam-web` |
| Nombre del servicio Docker Compose API | `mlops-api` |
| Nombre del servicio Docker Compose web | `mlops-web` |
| Puerto local del contenedor API | `5500` |
| Puerto local del contenedor web | `8501` |
| Puerto de la workstation para acceder a la API | `5500` |
| Puerto de la workstation para acceder a la web | `8501` |
| Puerto local del contenedor Prometheus | `9090` |
| Puerto local del contenedor Grafana | `3000` |
| Nombre de la imagen del contenedor API | `mlops-exam-api` |
| Nombre de la imagen del contenedor web | `mlops-exam-web` |

**Añadir al documento entregable en formato Word:**

- Salida de `docker images`.
- Salida de `docker compose up`.
- Salida de `docker ps`.
- Salida de los comandos `docker build …` ejecutados para construir imágenes.
- Salida de `docker logs mlops-exam-api`.
- Salida de `docker logs mlops-exam-web`.
- Captura de pantalla con la web de predicción realizando correctamente una predicción.

### 2. Dashboards en Grafana (1 punto)

En el fichero de Docker Compose se ha incluido el despliegue de un contenedor de Grafana y otro de Prometheus.

1. Crear un dashboard llamado **«Predicciones IRIS Examen 2026»** y un panel que muestre la métrica `iris_prediction_count_total` del contenedor con un gráfico **Time Series** y la suma del total de predicciones en los últimos **30 minutos**. Se recomienda realizar al menos **15 predicciones** de distinto resultado para tener valores diversos en el dashboard.
2. Añadir al dashboard **«Predicciones IRIS Examen 2026»** otro panel que muestre la métrica `iris_prediction_count_total` del contenedor con un gráfico **Gauge** y la suma del total de predicciones en los últimos **30 minutos**.

**Añadir al documento entregable en formato Word:**

- Captura de pantalla de ambos paneles del dashboard con la configuración de ambos visible, así como la consulta resultante en formato **PromQL**.

### 3. Despliegue de modelo en clúster GKE de manera automatizada mediante GitHub Actions (2 puntos)

Crear un clúster GKE completando el código proporcionado en el repositorio, con los siguientes requisitos:

| Requisito | Valor |
| --- | --- |
| Número de workers | `2` |
| Nombre | `nombredelalumno-mlops-gke-cluster` (ejemplo: `jvherrera-mlops-gke-cluster`) |
| Región | `us-central1` |
| Zona | `us-central1-a` |

Desplegar la aplicación completando el código del workflow de GitHub Actions disponible en el repositorio:

| Requisito | Valor |
| --- | --- |
| Nombre del pod API | `mlops-exam-api` |
| Nombre del pod web | `mlops-exam-web` |
| Label `app` de la API | `mlops-exam-api` |
| Label `app` de la web | `mlops-exam-web` |
| Puerto local del contenedor API | `5500` |
| Puerto local del contenedor web | `8501` |
| Nombre de la imagen API | `mlops-exam-api` |
| Nombre de la imagen web | `mlops-exam-web` |

**Requisitos de servicios y seguridad:**

- El servicio **`mlops-web-service`** debe ser accesible desde Internet por el puerto **80**.
- El servicio **`mlops-api-service`** **NO** debe ser accesible desde Internet. Solo debe ser accesible desde servicios desplegados en el clúster de Kubernetes por el puerto **5500**.
- Ninguna de las imágenes subidas al registro de imágenes de GKE debe contener vulnerabilidades de tipo **HIGH**.

Definir y usar correctamente las siguientes variables y secretos en la sección correspondiente de GitHub Actions:

| Nombre | Tipo |
| --- | --- |
| `GCP_PROJECT_ID` | Variable |
| `GCP_SA_KEY` | Secreto |
| `GKE_CLUSTER` | Variable |
| `GKE_ZONE` | Variable |

Solucionar los errores que vayan surgiendo durante el despliegue, tanto en el workflow de GitHub Actions como durante el despliegue de los pods en el clúster Kubernetes GKE.

**Añadir al documento entregable en formato Word:**

- Captura de pantalla de la web de predicciones realizando una predicción.
- Captura de pantalla de los pods ejecutándose correctamente.

### 4. KServe: auditoría y corrección de un manifiesto YAML (1 punto)

Un miembro del equipo de ingeniería de modelos ha intentado migrar el despliegue de un modelo propio *fine-tuneado* (`mi-org/gemma-2b-finetuned`, repositorio privado en Hugging Face, ~2,5B parámetros) a un clúster GKE que únicamente dispone de nodos CPU (`e2-standard-4`, con 4 vCPU y 16 GB de RAM por nodo).

Al aplicar el siguiente manifiesto `InferenceService`, el despliegue falla reiteradamente. **Identifica 4 problemas técnicos** en esta configuración y explica brevemente cómo corregir cada uno para que el modelo arranque y responda de forma estable (**0,25 puntos por cada problema correctamente identificado y resuelto**):

```yaml
apiVersion: serving.kserve.io/v1beta1
kind: InferenceService
metadata:
  name: gemma-custom-cpu
spec:
  predictor:
    model:
      modelFormat:
        name: huggingface
      args:
        - --model_id=mi-org/gemma-2b-finetuned
        - --backend=huggingface
        - --dtype=float16
        - --max_model_len=8192
      resources:
        limits:
          cpu: "4"
          memory: "4Gi"
          nvidia.com/gpu: "1"
        requests:
          cpu: "2"
          memory: "4Gi"
```

