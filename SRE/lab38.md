# Lab S38 - Template de Postmortem y Análisis de Incidentes

> **Duración:** 60 minutos · **Objetivo:** Gestionar incidentes y aprender de fallos

---

## Ejercicio 4: Simulación - Incidente en devops-app

**Contexto:** Hoy a las 12:02, el dashboard de Grafana muestra que la disponibilidad bajó a 85%. Los usuarios reportan errores 500. Comenzamos el proceso de incident response.

### Paso 4.1: Documento de Incidente EN VIVO

# INCIDENTE: Error 500 en devops-app - EN VIVO

## Estado ACTUAL

**Hora:** 12:02
**Estado:** 🔴 ACTIVO
**Disponibilidad:** 85% (SLO: 99.9%)
**Error Budget impactado:** 14.9 minutos
**Usuarios afectados:** 500+

## MTTR (Mean Time To Recover)

**Inicio:** 12:02
**Tiempo transcurrido:** 9 minutos
**Estado:** Investigando

## Acciones inmediatas en progreso

- [X]  Incident Commander designado: Maria (DevOps Lead)
- [X]  Comprobar eventos en Kubernetes
- [X]  Revisar logs de la aplicación
- [X]  Evaluar rollback vs Fix Forward
- [X]  Iniciar rollback de la versión v2.3.1
- [X]  Verificar recuperación del servicio

---

### Paso 4.2: Timeline del Incidente

# Timeline del Incidente


| Hora  | Evento                                           | Responsable  | Estado            |
| ----- | ------------------------------------------------ | ------------ | ----------------- |
| 12:02 | Alerta Grafana: Disponibilidad < 90%             | AlertManager | 🔔 Detectado      |
| 12:03 | IC revisa dashboard de Prometheus                | Maria        | 🔍 Investigación |
| 12:04 | Revisa últimos 3 eventos de deploy              | Maria        | 🔍 En progreso    |
| 12:05 | Encuentra que v2.3.1 se desplegó hace 2 minutos | Maria        | 📌 Causa probable |
| 12:06 | Inicia rollback con`kubectl rollout undo`        | Carlos       | ⏮️ Acción      |
| 12:08 | Rollback completado, pod reiniciando             | Carlos       | ⌛ Verificación  |
| 12:09 | Verifica Prometheus: disponibilidad sube a 99.5% | Maria        | ✅ Verificado     |
| 12:11 | Incidente resuelto, comunicado a Slack           | Maria        | ✅ CERRADO        |

**Duración total:** 9 minutos

---

## Ejercicio 5: Postmortem Blameless Completo

# POSTMORTEM: Deploy v2.3.1 causó Error 500

**Fecha:** 30 Noviembre 2026
**Duración:** 9 minutos 
**Impacto:** 500+ usuarios afectados. La API presentó errores y la disponibilidad cayó a 85%.
**SLO impacto:** 9 minutos consumidos del Error Budget de disponibilidad 99.9%.
**Crítico:** No — el incidente fue contenido, pero consumió parte del Error Budget.

---

## Resumen Ejecutivo

A las 12:02 se detectó una caída de disponibilidad en `devops-app` después del despliegue de la versión v2.3.1.

El nuevo código contenía un error en la validación de inputs que provocó que aproximadamente 15% de los requests retornaran Error 500.

Grafana y AlertManager detectaron automáticamente el problema. El equipo identificó el deploy reciente como causa probable e inició un rollback manual.

El servicio se recuperó completamente a las 12:11.

### Lecciones aprendidas

1. No se ejecutaron tests de carga suficientes antes del deploy.
2. El rollback requiere intervención manual.
3. No existe un Canary Deployment para validar una nueva versión con poco tráfico antes de enviarla al 100% de los usuarios.

---

## Timeline Detallado


| Hora     | Actor         | Acción                                                        | Duración acumulada |
| -------- | ------------- | -------------------------------------------------------------- | ------------------- |
| 12:02:00 | Pipeline CI   | Deploy v2.3.1 en 1 réplica                                    | 0:00                |
| 12:02:30 | Health Check  | Primer pod pasa health check                                   | 0:30                |
| 12:02:45 | Load Balancer | Comienza a enviar tráfico al pod nuevo                        | 0:45                |
| 12:03:00 | Sistema       | Requests comienzan a retornar Error 500                        | 1:00                |
| 12:03:15 | AlertManager  | Dispara alerta: Error rate > 5%                                | 1:15                |
| 12:03:20 | Grafana       | Envía alerta crítica                                         | 1:20                |
| 12:03:30 | Maria (IC)    | Abre Prometheus e inicia investigación                        | 1:30                |
| 12:04:00 | Maria         | Identifica tasa de error elevada                               | 2:00                |
| 12:04:30 | Maria         | Relaciona el problema con v2.3.1                               | 2:30                |
| 12:05:00 | Maria         | Confirma que el deploy reciente es la causa probable           | 3:00                |
| 12:06:00 | Carlos (SRE)  | Ejecuta`kubectl rollout undo deployment/devops-app -n staging` | 4:00                |
| 12:06:30 | Kubernetes    | Termina pods de la nueva versión                              | 4:30                |
| 12:07:00 | Kubernetes    | Crea pods con la versión anterior                             | 5:00                |
| 12:07:30 | Kubernetes    | Pods anteriores pasan a estado Running                         | 5:30                |
| 12:08:00 | Load Balancer | Redirige tráfico hacia la versión estable                    | 6:00                |
| 12:09:00 | Maria         | Verifica Prometheus: Error rate = 0%                           | 7:00                |
| 12:09:30 | Maria         | Verifica disponibilidad: 99.5% ✅                              | 7:30                |
| 12:10:00 | Maria         | Comunica recuperación del servicio                            | 8:00                |
| 12:11:00 | Equipo        | Incidente marcado como cerrado                                 | 9:00                |

---

## Análisis de Causa Raíz - 5 Whys

### Problema

La versión v2.3.1 provocó errores HTTP 500.

### 1. ¿Por qué el servicio retornó Error 500?

Porque el nuevo código contenía un bug en la validación de inputs.

### 2. ¿Por qué no detectamos el bug antes del deploy?

Porque el pipeline de testing no cubría suficientemente el patrón de requests que provocaba el fallo.

### 3. ¿Por qué el pipeline no cubría ese escenario?

Porque no existían pruebas de carga o validaciones adicionales obligatorias para este tipo de cambio.

### 4. ¿Por qué esas pruebas no eran obligatorias?

Porque no existía un criterio de QA formal que definiera qué validaciones eran necesarias antes de desplegar.

### 5. ¿Por qué no existía ese criterio de QA?

Porque el proceso de CI/CD todavía no tenía un estándar de calidad formal para todos los deployments.

---

## Acciones Correctivas


| Acción Correctiva                                       | Tipo       | Responsable | Fecha límite | Prioridad |
| -------------------------------------------------------- | ---------- | ----------- | ------------- | --------- |
| Agregar tests de carga al pipeline CI                    | Preventiva | QA Team     | 2026-12-02    | P1        |
| Configurar Canary Deployment con 5% del tráfico inicial | Preventiva | DevOps      | 2026-12-05    | P1        |
| Implementar rollback automático si Error Rate > 10%     | Preventiva | DevOps      | 2026-12-15    | P2        |
| Revisar tests unitarios de validación de inputs         | Correctiva | Dev Lead    | 2026-12-01    | P1        |
| Documentar checklist de QA antes de deploy               | Preventiva | QA Lead     | 2026-12-03    | P2        |

---

## Lo que funcionó bien

### ✅ Alerta automática en Grafana

- El problema fue detectado rápidamente.
- El equipo no dependió únicamente de reportes de usuarios.
- La métrica de disponibilidad permitió identificar el impacto.

### ✅ Rollback con Kubernetes

- El equipo pudo regresar rápidamente a una versión estable.
- No fue necesario reconstruir servidores manualmente.
- Kubernetes gestionó la recreación de los pods.

### ✅ Incident Commander designado

- Existió una persona responsable de coordinar el incidente.
- Se redujo la duplicación de esfuerzos.
- Las tareas se asignaron de forma clara.

---

## Lo que podría mejorar

### ⚠️ MTTR de 9 minutos

**Situación actual:** 9 minutos.

**Objetivo:** reducirlo a menos de 5 minutos.

**Mejora:** implementar rollback automático basado en Error Rate.

### ⚠️ No existe Canary Deployment

Actualmente una versión nueva puede recibir demasiado tráfico antes de validar su comportamiento.

**Mejora propuesta:**

```text
5% tráfico → nueva versión
95% tráfico → versión estable
```

Después de validar métricas durante algunos minutos:

```text
100% tráfico → nueva versión
```

### ⚠️ No hay tests de carga suficientes

El incidente pudo haber sido detectado antes de llegar al ambiente con usuarios.

**Mejora:** agregar pruebas automáticas de carga y validación al pipeline.

### ⚠️ Comunicación del incidente

La comunicación podría automatizarse aún más.

**Mejora:** integrar AlertManager con canales adicionales para incidentes críticos.

---

## Métricas Post-Incidente

### Antes de las acciones correctivas

- MTTR: 9 minutos
- Rollback: manual
- Canary Deployment: no disponible
- Tests de carga: no obligatorios
- Error Budget consumido por incidente: 9 minutos

### Objetivo después de las acciones correctivas

- MTTR objetivo: < 2 minutos
- Rollback: automático según SLI
- Canary Deployment: habilitado
- Tests de carga: parte obligatoria del pipeline
- Menor impacto sobre Error Budget

---

## Próximos pasos

- [ ]  Revisar este postmortem con el equipo
- [ ]  Priorizar acciones P1
- [ ]  Agregar tests de carga
- [ ]  Implementar Canary Deployment
- [ ]  Implementar rollback automático
- [ ]  Revisar métricas de disponibilidad y Error Rate
- [ ]  Revisar nuevamente los SLIs y SLOs

---

## Ejercicio 6: Postmortem Simulado - OOM en devops-app

# POSTMORTEM: OOM (Out of Memory) en devops-app

**Fecha:** 30 Noviembre 2026
**Inicio:** 10:00
**Fin:** 11:35
**Impacto visible para usuarios:** aproximadamente 2 minutos de latencia elevada mientras Kubernetes recreaba el pod.
**Componente afectado:** `devops-app`
**Tipo de incidente:** OOM - Out of Memory

---

## Resumen Ejecutivo

A las 10:00 se observó que el consumo de memoria de uno de los pods de `devops-app` comenzó a crecer progresivamente.

El consumo continuó aumentando hasta alcanzar el 100% del límite configurado aproximadamente a las 11:30. Kubernetes terminó el contenedor debido a falta de memoria y posteriormente creó un nuevo pod.

Durante la recreación y arranque del pod, los usuarios experimentaron aproximadamente 2 minutos de latencia elevada.

El servicio se recuperó después de que el nuevo pod alcanzó el estado `Running` y pasó correctamente sus readiness probes.

---

## Timeline


| Hora  | Evento                                                 |
| ----- | ------------------------------------------------------ |
| 10:00 | La memoria de`devops-app` comienza a crecer lentamente |
| 10:15 | Grafana muestra crecimiento sostenido en memoria       |
| 10:30 | El pod continúa aumentando su consumo                 |
| 10:45 | El consumo alcanza aproximadamente 60% del límite     |
| 11:00 | Memoria alcanza aproximadamente 75% del límite        |
| 11:15 | Memoria supera aproximadamente 90% del límite         |
| 11:25 | Pod se acerca al 100% de su límite                    |
| 11:30 | El pod alcanza el límite de memoria                   |
| 11:30 | Kubernetes termina el contenedor por OOM               |
| 11:31 | Kubernetes comienza a crear/reiniciar el pod           |
| 11:31 | Usuarios comienzan a experimentar latencia elevada     |
| 11:32 | Nuevo contenedor inicia                                |
| 11:33 | Readiness Probe comienza a validar el servicio         |
| 11:33 | Pod pasa a estado Ready                                |
| 11:34 | Latencia vuelve a niveles normales                     |
| 11:35 | Incidente declarado resuelto                           |

---

## Causa Raíz - 5 Whys

### 1. ¿Por qué el pod fue terminado?

Porque alcanzó el 100% del límite de memoria configurado.

### 2. ¿Por qué alcanzó el límite de memoria?

Porque el consumo aumentó continuamente durante aproximadamente 90 minutos.

### 3. ¿Por qué el consumo aumentó continuamente?

Porque la aplicación retenía memoria durante el procesamiento y no la liberaba correctamente.

### 4. ¿Por qué no detectamos el crecimiento antes de alcanzar el límite?

Porque no existía una alerta preventiva suficientemente temprana sobre el porcentaje de uso de memoria.

### 5. ¿Por qué no existía esa alerta?

Porque el monitoreo estaba enfocado principalmente en disponibilidad, CPU y estado de los pods, pero no existía un umbral preventivo específico para memoria.

### Causa raíz

**Falta de control preventivo sobre el crecimiento de memoria y ausencia de una alerta temprana que permitiera actuar antes de alcanzar el límite configurado.**

---

## Acciones Correctivas


| Acción                                                              | Responsable | Fecha límite | Prioridad |
| -------------------------------------------------------------------- | ----------- | ------------- | --------- |
| Crear alerta cuando memoria supere 80% del límite durante 5 minutos | DevOps      | 2026-12-02    | P1        |
| Analizar y corregir posibles Memory Leaks en`devops-app`             | Developer   | 2026-12-05    | P1        |
| Ejecutar pruebas de carga y memoria antes de futuros deploys         | QA / DevOps | 2026-12-07    | P2        |

---

## Lo que funcionó bien

### ✅ Kubernetes recuperó automáticamente el pod

El pod fue recreado sin necesidad de intervención manual.

### ✅ Readiness Probe protegió el tráfico

El nuevo pod no recibió tráfico hasta encontrarse listo.

### ✅ El servicio se recuperó rápidamente

El impacto para los usuarios fue de aproximadamente 2 minutos de latencia elevada.

### ✅ Grafana permitió visualizar el crecimiento de memoria

La información histórica ayudó a analizar el comportamiento previo al OOM.

---

## Lo que podría mejorar

### ⚠️ Falta alerta preventiva de memoria

El crecimiento fue progresivo durante aproximadamente 90 minutos, por lo que existía suficiente tiempo para detectar la situación.

**Mejora:**

```text
Memoria > 80% durante 5 minutos
```

### ⚠️ Posible Memory Leak

Debe analizarse el comportamiento de la aplicación para determinar por qué la memoria nunca regresó a niveles normales.

### ⚠️ Capacidad insuficiente ante pérdida de un pod

El incidente provocó latencia elevada mientras Kubernetes recuperaba capacidad.

**Mejora:**

Mantener múltiples réplicas y revisar los límites de recursos.

---

## Métricas del Incidente

```text
Inicio del crecimiento: 10:00
OOM: 11:30
Recuperación total: 11:35
Latencia elevada para usuarios: aproximadamente 2 minutos
Recuperación: automática mediante Kubernetes
```

---

## Aprendizajes

- Los límites de memoria protegen al clúster, pero no sustituyen el monitoreo.
- Una alerta preventiva habría permitido intervenir antes del OOM.
- Kubernetes permitió recuperar automáticamente la aplicación.
- Las readiness probes redujeron el riesgo de enviar tráfico a un pod no preparado.
- Deben realizarse pruebas de consumo de memoria antes de despliegues importantes.

---

# Template de Postmortem

# Postmortem: [Nombre del Incidente]

**Fecha:** DD/MM/YYYY
**Duración:** XX minutos
**Impacto:** [X usuarios afectados, Y% del tráfico impactado]
**SLO impacto:** [X minutos del Error Budget consumidos]

---

## Resumen Ejecutivo

[2-3 oraciones explicando qué pasó, cuánto duró y cómo se resolvió.]

---

## Timeline


| Hora  | Evento                       |
| ----- | ---------------------------- |
| 14:00 | Deploy de nueva versión     |
| 14:15 | Alerta de Grafana            |
| 14:18 | Incident Commander designado |
| 14:20 | Rollback iniciado            |
| 14:23 | Servicio restaurado          |

---

## Causa Raíz - 5 Whys

1. ¿Por qué falló el servicio? Porque...
2. ¿Por qué ocurrió? Porque...
3. ¿Por qué no se detectó antes? Porque...
4. ¿Por qué no existía prevención? Porque...
5. ¿Por qué el proceso permitió esto? Porque...

### Causa raíz

[Escribir aquí la causa sistémica del incidente.]

---

## Acciones Correctivas


| Acción                              | Responsable | Fecha límite |
| ------------------------------------ | ----------- | ------------- |
| Agregar test de carga al pipeline CI | Developer   | DD/MM/YYYY    |
| Configurar alerta preventiva         | DevOps      | DD/MM/YYYY    |
| Mejorar proceso de despliegue        | DevOps      | DD/MM/YYYY    |

---

## Aprendizajes

### Lo que funcionó bien

- [Ejemplo: El rollback tardó pocos minutos]
- [Ejemplo: Las alertas detectaron automáticamente el incidente]

### Lo que podría mejorar

- [Ejemplo: La detección tardó demasiado]
- [Ejemplo: El rollback todavía depende de intervención manual]

---

## Próximos pasos

- [ ]  Revisar postmortem con el equipo
- [ ]  Crear tareas para acciones correctivas
- [ ]  Priorizar acciones P1
- [ ]  Validar mejoras implementadas
- [ ]  Revisar nuevamente SLIs y SLOs

---
