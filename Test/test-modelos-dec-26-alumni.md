# Examen teórico de Ingeniería de Modelos - Máster en Inteligencia Artificial - Convocatoria ordinaria Diciembre 2026
 
### Consideraciones e instrucciones del examen
- **Puntuación:** 0,2 puntos por cada pregunta correcta (20 preguntas. 4,0 puntos en total).
- **Penalización:** Las respuestas incorrectas **no penalizan**.
- **Opciones válidas:** Cada pregunta puede tener **una o dos respuestas válidas**.
- **Criterio de evaluación:** Es necesario marcar **todas** las opciones correctas (y ninguna incorrecta) para obtener la puntuación de la pregunta.
- **Formato de respuesta:** Indicar las letras en el campo `Respuesta:` al final de cada pregunta (ejemplo: `Respuesta: a,c` o `Respuesta: b`).

---

### Preguntas

**1. Al configurar un proyecto con DVC y ejecutar un pipeline definido en `dvc.yaml`, ¿qué ocurre cuando se lanza el comando `dvc repro`?**
* A. Reconstruye y ejecuta únicamente las etapas (stages) cuyas dependencias, código o parámetros hayan cambiado respecto al registro en `dvc.lock`.
* B. Descarga automáticamente todos los datasets históricos desde el almacenamiento remoto en la nube para recalcular el hash MD5 de cada archivo.
* C. Elimina todas las versiones anteriores de los modelos almacenados en el caché local y fuerza la ejecución completa del grafo desde el principio.
* D. Comprueba si el archivo `dvc.lock` coincide con los archivos de entrada y actualiza el estado de las métricas sin volver a ejecutar los scripts.

**Respuesta: a** 

**2. En un flujo de trabajo colaborativo con Gitflow para MLOps, ¿cuáles de las siguientes prácticas son recomendables al trabajar con ramas de experimentación (`feature/` o `exp/`)?**
* A. Realizar un `git push --force` directamente sobre la rama `main` cada vez que un nuevo experimento mejore las métricas del modelo base.
* B. Mantener las ramas de experimento aisladas de `main` y realizar merges o Pull Requests tras validar los resultados del modelo en CI/CD.
* C. Resolver los conflictos en archivos de configuración como `params.yaml` revisando manualmente las diferencias antes de confirmar el merge.
* D. Modificar el historial de commits de la rama `main` con `git rebase` después de que varios ingenieros hayan descargado los últimos cambios.

**Respuesta: b,c** 

**3. Durante el versionado de datos con DVC, ¿cuál es la diferencia funcional entre los comandos `dvc pull` y `dvc checkout`?**
* A. `dvc pull` descarga los datos desde el remoto al caché local y actualiza el workspace; `dvc checkout` solo actualiza el workspace desde el caché local.
* B. `dvc pull` se utiliza exclusivamente para descargar archivos de configuración YAML de Git, mientras que `dvc checkout` descarga los datasets binarios pesados.
* C. `dvc pull` sube los artefactos modificados al servidor remoto en la nube, mientras que `dvc checkout` valida la integridad de los hashes MD5 en local.
* D. `dvc pull` y `dvc checkout` realizan exactamente la misma operación en remoto, diferenciándose solo en que el segundo funciona con modelos de PyTorch.

**Respuesta: a** 

**4. Al diseñar un Threat Modeling para un sistema de inferencia en producción, ¿qué medidas mitigan directamente amenazas de tipo 'Spoofing' (Suplantación) o 'Tampering' (Manipulación)?**
* A. Replicar los pods de inferencia en múltiples zonas de disponibilidad para garantizar que el servicio no caiga ante un pico repentino de tráfico.
* B. Validar firmas digitales y checksums de los artefactos del modelo antes de cargarlos en el servidor de inferencia para asegurar su integridad.
* C. Implementar autenticación mutua TLS (mTLS) entre microservicios para verificar criptográficamente la identidad de quien realiza las peticiones.
* D. Incrementar el tiempo de retención de los logs del clúster en disco sin cifrar para almacenar un histórico más amplio de las consultas realizadas.

**Respuesta: b,c** 

**5. En un pipeline de CI/CD que integra Trivy para asegurar contenedores de MLOps, ¿qué capacidades de análisis ofrece esta herramienta?**
* A. Detectar vulnerabilidades conocidas (CVEs) tanto en paquetes del sistema operativo de la imagen Docker como en dependencias de Python.
* B. Ejecutar pruebas de penetración dinámicas (DAST) en tiempo real sobre el endpoint REST de KServe para encontrar fallos en la lógica de negocio.
* C. Identificar configuraciones inseguras (misconfigurations) en manifiestos de Kubernetes, archivos Dockerfile o plantillas de infraestructura.
* D. Evaluar métricas de equidad (fairness) y sesgos demográficos en los conjuntos de datos de entrenamiento antes de subirlos al registro.

**Respuesta: a,c** 

**6. En un flujo de MLOps con GitHub Actions, ¿qué riesgos o limitaciones existen al gestionar credenciales y ejecutar entrenamientos pesados?**
* A. Las variables definidas en `vars` se muestran en texto plano en los logs de ejecución, por lo que nunca deben almacenar tokens o contraseñas.
* B. Los `secrets` configurados en el repositorio se enmascaran en los logs del runner para evitar su exposición accidental durante la ejecución del job.
* C. Los runners estándar alojados por GitHub permiten virtualizar GPUs NVIDIA dedicadas directamente en memoria RAM sin ningún coste adicional.
* D. GitHub Actions prohíbe completamente la conexión de runners auto-alojados (Self-hosted Runners) que dispongan de hardware acelerado por GPU.

**Respuesta: a,b** 

**7. Para reducir la superficie de ataque en imágenes Docker destinadas a inferencia de modelos, ¿cuáles de las siguientes son buenas prácticas de seguridad?**
* A. Utilizar compilaciones multi-etapa (multi-stage builds) para no incluir herramientas de compilación ni librerías innecesarias en la imagen final.
* B. Ejecutar el proceso principal del servidor de inferencia utilizando siempre el usuario `root` para evitar errores de permisos al leer los pesos.
* C. Emplear imágenes base oficiales, verificadas y minimalistas (como variantes `slim` o `distroless`) fijando la versión exacta mediante digest.
* D. Descargar los pesos del modelo y los scripts de inferencia desde repositorios públicos sin verificar en cada arranque del contenedor en producción.

**Respuesta: a,c** 

**8. Al desplegar una arquitectura local de MLOps con Docker Compose, ¿qué configuraciones permiten una comunicación y persistencia adecuadas entre servicios?**
* A. Definir un volumen de tipo bind-mount o volumen nombrado en el YAML para persistir los artefactos de modelos y bases de datos fuera del contenedor.
* B. Referenciar otros contenedores de la misma red utilizando el nombre del servicio definido en el YAML gracias a la resolución DNS interna.
* C. Utilizar siempre la dirección IP privada fija del equipo anfitrión dentro del código Python para conectar el entrenador con el servidor MLflow.
* D. Configurar la directiva `EXPOSE 8080` en el Dockerfile para que Docker Compose sincronice automáticamente todos los archivos generados con el host.

**Respuesta: a,b** 

**9. Necesitas depurar un contenedor de entrenamiento que acaba de finalizar con un error inesperado usando Docker Compose. ¿Qué comandos son útiles para inspeccionar su estado y salida?**
* A. `docker compose logs -f <servicio>` para seguir los registros de salida del servicio y detectar la traza exacta de la excepción.
* B. `docker compose build --logs` para visualizar en tiempo real el consumo de memoria RAM y los errores de ejecución del contenedor.
* C. `docker compose ps` para comprobar rápidamente el estado de los servicios y verificar si el contenedor salió con un código de error.
* D. `docker compose restart --trace` para reanudar el contenedor fallido imprimiendo automáticamente las últimas líneas de salida estándar.

**Respuesta: a,c** 



**10. En KServe, ¿qué componentes o mecanismos intervienen en la gestión de tráfico y en el ciclo de vida de una petición de inferencia?**
* A. El componente `Transformer` permite ejecutar lógica de pre-procesamiento y post-procesamiento alrededor de la llamada al predictor del modelo.
* B. Knative junto con el Ingress Controller (por ejemplo, Istio) habilita estrategias de despliegue gradual (Canary) y autoescalado a cero.
* C. El componente `ConfigMap` de Kubernetes es el encargado de convertir los JSON recibidos en tensores optimizados antes de pasarlos a la GPU.
* D. El demonio `kube-proxy` analiza la distribución estadística de las predicciones para enrutar tráfico automáticamente hacia el mejor modelo.

**Respuesta: b,d** 

**11. Al monitorizar un modelo en producción con Prometheus y Grafana, ¿qué indicadores reflejan degradación de datos o del rendimiento estadístico del modelo?**
* A. Un cambio sostenido en la distribución de las features de entrada respecto a la línea base de entrenamiento (Data Drift).
* B. El incremento repentino en la tasa de reinicios del contenedor del predictor por superar el límite máximo de memoria RAM.
* C. Una desviación progresiva en la distribución o entropía de las predicciones emitidas por el modelo en una ventana temporal.
* D. Un aumento constante del uso de CPU y del tiempo de espera de I/O en disco en el nodo trabajador donde corre el servidor.

**Respuesta: a,c** 

**12. ¿Qué estrategia de despliegue en Kubernetes/KServe permite validar una nueva versión de un modelo enviándole inicialmente solo el 10% del tráfico de usuarios reales?**
* A. Despliegue de tipo Recreate, deteniendo todos los pods antiguos antes de iniciar la nueva versión del predictor para evitar conflictos.
* B. Despliegue Canary (Canario), configurando el campo `canaryTrafficPercent` en el recurso `InferenceService` para repartir el tráfico.
* C. Despliegue Blue-Green mediante un `Secret` de Kubernetes que cifra las peticiones destinadas a la versión de prueba del modelo.
* D. Despliegue Rollout manual utilizando `kubectl edit configmap` para sustituir progresivamente el binario del modelo en caliente.

**Respuesta: b** 

**13. En un entorno MLOps con MLflow y Git, ¿qué ventaja aporta vincular el ID de ejecución (`run_id`) de MLflow con el hash del commit de Git y el estado de DVC?**
* A. Permite garantizar la reproducibilidad exacta del experimento al conocer qué código, hiperparámetros y versión de datos generaron el modelo.
* B. Elimina la necesidad de utilizar contenedores Docker o entornos virtuales de Python al ejecutar el modelo en servidores de producción.
* C. Sustituye automáticamente el almacenamiento remoto en S3 o GCS, guardando todos los pesos del modelo directamente en el historial de Git.
* D. Permite que los modelos entrenados en entornos locales se conviertan sin pérdida de precisión al formato ONNX para inferencia en CPU.

**Respuesta: a** 

**14. En la arquitectura de una Feature Store como Feast, ¿cuál es la diferencia principal entre el *Offline Store* y el *Online Store*?**
* A. El Offline Store sirve features con baja latencia en inferencia; el Online Store almacena históricos para entrenamiento batch.
* B. El Offline Store almacena históricos para entrenamiento; el Online Store sirve los últimos valores con baja latencia en inferencia.
* C. El Offline Store solo admite bases de datos en memoria como Redis, mientras que el Online Store se apoya en BigQuery o Snowflake.
* D. El Offline Store reemplaza completamente al Model Registry de MLflow, mientras que el Online Store gestiona las métricas de Prometheus.

**Respuesta: b** 

**15. Dentro del modelo de datos de Feast, ¿qué función cumplen los objetos `Entity` y `FeatureView`?**
* A. `Entity` define la clave primaria lógica (ej. `user_id`) que identifica el objeto al que se asocian las features en el tiempo.
* B. `FeatureView` agrupa un conjunto lógico de features junto con su esquema, fuente de datos (`source`), entidad asociada y TTL.
* C. `Entity` almacena físicamente las tablas de hiperparámetros de entrenamiento en un bucket S3 cifrado para su uso en MLflow.
* D. `FeatureView` actúa como el balanceador de carga de Kubernetes que redirige las peticiones HTTP hacia el servidor Redis de Feast.

**Respuesta: a,b** 

**16. ¿Qué ocurre en Feast al ejecutar el comando `feast materialize`?**
* A. Compila el código Python de las transformaciones de features en una imagen Docker lista para desplegarse en el clúster de KServe.
* B. Elimina los registros históricos antiguos del Offline Store para liberar espacio en disco y reducir los costes de almacenamiento.
* C. Carga los valores más recientes de las features desde el Offline Store hacia el Online Store para un rango de fechas determinado.
* D. Genera automáticamente un informe estadístico en formato HTML comparando la precisión del modelo antes y después del entrenamiento.

**Respuesta: c** 


**17. En un clúster de Kubernetes, un Pod de inferencia aparece en estado `Pending` durante varios minutos. ¿Qué pasos y comandos ayudan a diagnosticar si el problema es falta de recursos (`requests`)?**
* A. Ejecutar `kubectl describe pod <nombre-pod>` para leer los eventos del scheduler, donde aparecerán avisos de memoria o CPU insuficiente.
* B. Ejecutar `kubectl logs <nombre-pod> --previous` para inspeccionar la traza de ejecución del modelo antes de que el contenedor fallara.
* C. Ejecutar `kubectl delete deployment <nombre>` para forzar que Kubernetes libere los límites de memoria asignados a los otros nodos.
* D. Ejecutar `kubectl top nodes` para verificar el consumo actual de recursos en el clúster y contrastarlo con lo solicitado por el Pod.

**Respuesta: a,b** 

**18. Dentro del marco de Threat Modeling STRIDE aplicado a un servicio de inferencia, ¿qué amenaza se produce si un atacante envía peticiones maliciosas masivas para saturar la GPU y dejar sin servicio a usuarios legítimos?**
* A. *Repudiation* (Repudio), ya que el atacante puede negar haber enviado las peticiones si los logs no están firmados digitalmente.
* B. *Denial of Service* (Denegación de Servicio), mitigada mediante *rate limiting*, cuotas de recursos y autoescalado en Kubernetes.
* C. *Elevation of Privilege* (Elevación de Privilegios), que ocurre cuando el proceso de inferencia accede al kernel del nodo anfitrión.
* D. *Tampering* (Manipulación), porque la saturación de la GPU altera permanentemente los pesos cuantizados almacenados en el contenedor.

**Respuesta: b** 

**19. En la matriz de amenazas MITRE ATLAS para sistemas de Inteligencia Artificial, ¿en qué consiste un ataque de tipo *Data Poisoning* (Envenenamiento de Datos) durante el ciclo de vida del modelo?**
* A. En inyectar datos manipulados o mal etiquetados en el conjunto de entrenamiento para degradar la precisión o introducir un *backdoor*.
* B. En consultar repetidamente la API de predicción para reconstruir o copiar una réplica aproximada del modelo propietario en la nube.
* C. En interceptar las credenciales de acceso al bucket de S3 para cifrar los archivos de datos históricos y exigir un rescate económico.
* D. En modificar los parámetros de *livenessProbe* de Kubernetes para provocar el reinicio constante de los contenedores de inferencia.

**Respuesta: a** 

**20. Según MITRE ATLAS, ¿qué diferencias existen entre un ataque de *Model Extraction* (Extracción de Modelo) y un ataque de *Evasion* (Evasión o Adversarial Examples)?**
* A. *Model Extraction* busca robar una copia funcional del modelo consultando su API; *Evasion* altera la entrada para engañar al modelo.
* B. *Model Extraction* modifica el código fuente del pipeline en GitHub Actions; *Evasion* borra las métricas almacenadas en Prometheus.
* C. *Model Extraction* afecta únicamente a modelos de visión por computador; *Evasion* se aplica exclusivamente a algoritmos de regresión.
* D. *Model Extraction* requiere acceso físico a los discos del servidor; *Evasion* se realiza siempre antes de iniciar el entrenamiento.

**Respuesta: a** 
