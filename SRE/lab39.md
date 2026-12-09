# Lab S39 – Análisis Twelve-Factor del Proyecto

> **Objetivo:** Evaluar el proyecto `devops-proyecto` contra los principios de Twelve-Factor App e implementar mejoras en los factores pendientes.

---

## Evaluación Twelve-Factor

| Factor | Descripción | ¿Implementado? | Evidencia en el proyecto |
|---|---|---|---|
| I. Codebase | Un repo, múltiples deploys | ✅ | `devops-proyecto` en GitHub |
| II. Dependencies | Dependencias declaradas | ✅ | `requirements.txt` |
| III. Config | Config en variables de entorno | ✅ | ConfigMap + Secrets en Kubernetes |
| IV. Backing services | DB como servicio adjunto | ✅ | PostgreSQL en Docker Compose |
| V. Build/Release/Run | Etapas separadas | ✅ | CI (build) → CD staging → CD prod |
| VI. Processes | App stateless | ✅ | Los pods no guardan estado local |
| VII. Port Binding | Expone servicio por puerto | ✅ | `EXPOSE 8000` en Dockerfile |
| VIII. Concurrency | Escalar vía procesos | ✅ | `replicas: 2` en Deployment |
| IX. Disposability | Arranque rápido y graceful shutdown | ✅ | `app.py` escucha `SIGTERM` y `SIGINT` mediante `graceful_shutdown()` |
| X. Dev/Prod Parity | Dev = Prod | ✅ | Misma imagen utilizada en los distintos ambientes |
| XI. Logs | Logs como streams | ✅ | stdout → `kubectl logs` |
| XII. Admin Processes | Admin tasks como procesos one-off | ✅ | `admin_tasks.py` con comandos `reporte` y `cleanup` |

---

# Acciones de mejora implementadas

## Factor IX – Disposability

### Problema identificado

La aplicación no tenía un mecanismo explícito para cerrar limpiamente cuando Kubernetes enviaba una señal de terminación.

Sin un graceful shutdown, un pod podía finalizar abruptamente durante un deployment, actualización o reinicio.

### Solución implementada

Se modificó `app.py` para escuchar las señales:

- `SIGTERM`
- `SIGINT`

Se creó la función:

```python
def graceful_shutdown(signum, frame):
    global app_running
    print("\n⏹️  Señal de cierre recibida. Cerrando app limpiamente...")
    app_running = False
```

También se registraron los handlers:

```python
signal.signal(signal.SIGTERM, graceful_shutdown)
signal.signal(signal.SIGINT, graceful_shutdown)
```

La aplicación permanece activa mediante un loop controlado:

```python
while app_running:
    time.sleep(1)
```

---

## Prueba de Graceful Shutdown

Se ejecutó:

```bash
python app.py
```

La aplicación inició correctamente:

```text
🚀 App iniciada. Presiona Ctrl+C para detener...
Buenas tardes, DevOps!
Buenas tardes, Mundo!
Adiós, DevOps!

📱 App en espera (escuchando señales)...
```

Después se presionó:

```text
Ctrl + C
```

Resultado:

```text
⏹️  Señal de cierre recibida. Cerrando app limpiamente...
✅ App finalizada correctamente
```

### Resultado

✅ El Factor IX quedó implementado correctamente.

La aplicación ahora puede cerrar de manera controlada cuando recibe una señal de terminación.

---

# Factor XII – Admin Processes

## Problema identificado

El proyecto no tenía tareas administrativas independientes de la aplicación principal.

Según Twelve-Factor, tareas como:

- generar reportes
- limpiar datos
- ejecutar procesos administrativos

deben ejecutarse como procesos independientes.

---

## Solución implementada

Se creó el archivo:

```text
admin_tasks.py
```

Este archivo permite ejecutar tareas administrativas mediante comandos separados.

### Comando `reporte`

Se ejecutó:

```bash
python admin_tasks.py reporte
```

Resultado:

```text
==================================================
📊 REPORTE DE LA APLICACIÓN
==================================================
Fecha/Hora: 2026-12-01 13:43:13
Status: ✅ Funcionando normalmente
Versión: 1.0
==================================================
```

---

## Comando `cleanup`

También se ejecutó:

```bash
python admin_tasks.py cleanup
```

Resultado:

```text
🧹 Iniciando limpieza de datos antiguos...
✅ Limpieza completada
```

### Resultado

✅ El Factor XII quedó implementado correctamente.

Las tareas administrativas ahora pueden ejecutarse como procesos separados de la aplicación principal.

---

# Resultado Final del Análisis Twelve-Factor

Después de implementar las mejoras correspondientes a los factores IX y XII, el proyecto cumple con los doce principios evaluados.

| Estado | Cantidad |
|---|---:|
| ✅ Implementados | 12 |
| ⚠️ Parcialmente implementados | 0 |
| ❌ No implementados | 0 |

---

## Checklist de implementación

- [x] Evalué los 12 factores de Twelve-Factor App
- [x] Agregué imports `signal`, `sys` y `time` a `app.py`
- [x] Creé la función `graceful_shutdown()`
- [x] Registré `SIGTERM` con `signal.signal()`
- [x] Registré `SIGINT` con `signal.signal()`
- [x] Probé el graceful shutdown con `Ctrl+C`
- [x] La aplicación mostró el mensaje de cierre correctamente
- [x] Creé el archivo `admin_tasks.py`
- [x] Implementé el comando `reporte`
- [x] Implementé el comando `cleanup`
- [x] Probé `python admin_tasks.py reporte`
- [x] Probé `python admin_tasks.py cleanup`
- [x] Actualicé los factores IX y XII a estado implementado

---

# Conclusión

El proyecto `devops-proyecto` fue evaluado utilizando los doce principios de Twelve-Factor App.

Inicialmente, los factores **IX. Disposability** y **XII. Admin Processes** requerían mejoras.

Para Disposability se implementó un graceful shutdown mediante señales `SIGTERM` y `SIGINT`.

Para Admin Processes se creó un script independiente llamado `admin_tasks.py`, que permite ejecutar tareas administrativas mediante los comandos `reporte` y `cleanup`.

Con estas mejoras, los doce factores evaluados quedan implementados en el proyecto.

---

## Checkpoint

- [x] Tabla Twelve-Factor completa
- [x] Factor IX corregido
- [x] Graceful Shutdown probado
- [x] Factor XII corregido
- [x] Admin Processes probado
- [x] Evidencias documentadas
- [x] 12 factores implementados