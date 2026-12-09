 # Lab S37 - Definir SLIs y SLOs para el Proyecto

> **Duración:** 60 minutos · **Objetivo:** Identificar métricas clave y calcular presupuesto de errores

## Ejercicio 1: Identificar SLIs apropiados para "devops-app"

**Contexto:** Nuestra aplicación "devops-app" en staging es un servicio que procesa requests HTTP. Vamos a identificar qué métricas importan realmente a los usuarios.

### Paso 1.1: Entender qué es un buen SLI

Un buen SLI responde: **"¿Qué percibe el usuario cuando algo va mal?"**

```text
❌ Malo: "CPU está al 85%" → El usuario no ve la CPU
❌ Malo: "Hay 1000 requests en cola" → El usuario solo ve latencia alta
✅ Bueno: "Las requests tardan más de 1 segundo" → El usuario lo siente
✅ Bueno: "50% de requests fallan con 500" → El usuario no puede usar la app
```

### Paso 1.2: Tabla de SLIs para devops-app

| Funcionalidad | SLI Candidato | ¿Es medible? | Cómo lo mide el usuario |
|---|---|---|---|
| **Disponibilidad** | % de requests que retornan status 2xx (no error 5xx) | ✅Sí (en logs/métricas) | Si hace click y la API responde o devuelve error |
| **Velocidad** | Latencia p95 (95% de requests < 200ms) | ✅ Sí (en métricas) | Si la app responde rápido o se congela esperando |
| **Confiabilidad** | % de operaciones que devuelven resultado correcto | ✅ Sí (con tests) | Si obtiene valores correctos o incorrectos |
| **Continuidad** | % de pods corriendo vs esperado (3 de 3, 2 de 3, etc.) | ✅ Sí (en Kubernetes) | Si la app se cae completamente o funciona lentamente |

### Paso 1.3: Criterios para validar buenos SLIs

1. **¿El usuario lo percibe directamente?**
   - ✅ "Latencia alta" → El usuario lo siente
   - ❌ "CPU al 85%" → El usuario no ve CPU

2. **¿Se puede medir objetivamente?**
   - ✅ "95% de requests < 200ms" → Número medible
   - ❌ "El sistema es rápido" → Subjetivo

3. **¿Refleja realmente la calidad del servicio?**
   - ✅ "Disponibilidad 99.9%" → Refleja si funciona
   - ❌ "Uptime del servidor" → No es lo mismo que disponibilidad del servicio

4. **¿Podemos mejorar directamente el SLI?**
   - ✅ "Reducir latencia p95" → Podemos optimizar código
   - ❌ "Latencia p99.99" → Demasiado extremo para enfocarse

### SLIs seleccionados para devops-app

#### ✅ SLI de Disponibilidad

- Usuario lo siente: Cuando hay error 500 no puede usar la app
- Medible: Contamos requests 2xx vs total
- Refleja calidad: Si está en 99.9%, el servicio funciona
- Mejora directa: Código más robusto y manejo de errores

#### ✅ SLI de Latencia p95

- Usuario lo siente: Espera larga = frustración
- Medible: Histogramas de duración de request
- Refleja calidad: Si es < 200ms, es rápido
- Mejora directa: Optimizar queries, cache y algoritmos

#### ⚠️ SLI de Confiabilidad del Cálculo

- Usuario lo siente: Resultados incorrectos = no confía en la app
- Medible: Tests después de cada operación
- Refleja calidad: Exactitud garantizada
- Mejora directa: Tests + validación + logging

#### ✅ SLI de Continuidad de Pods

- Usuario lo siente: Si la app cae, no puede acceder
- Medible: Kubernetes replica status
- Refleja calidad: Si hay menos pods de los esperados, puede existir degradación
- Mejora directa: Configurar resource limits, health checks, readiness y liveness probes

---

## Ejercicio 2: Calcular Error Budgets

**Concepto clave:** El Error Budget es cuánto downtime permitimos sin incumplir el SLO.

### Paso 2.1: Fórmula

```text
Error Budget (%) = 100% - SLO

Error Budget (minutos/mes) =
Error Budget decimal × 43200
```

Donde:

```text
43200 minutos = 30 días × 24 horas × 60 minutos
```

### Paso 2.2: Ejemplos

#### Ejemplo 1: Startup pequeña con SLO 99.0%

```text
Error Budget = 100% - 99.0%
             = 1.0%

1.0% = 0.01

0.01 × 43200 = 432 minutos

432 / 60 = 7.2 horas
```

**Interpretación:**

La aplicación puede estar DOWN un total de 7.2 horas en el mes sin incumplir el SLO.

Con este presupuesto podemos:

- Hacer mantenimiento: 2 horas/mes
- Tolerar 3-4 pequeños incidentes

#### Ejemplo 2: Plataforma importante con SLO 99.9%

```text
Error Budget = 100% - 99.9%
             = 0.1%

0.1% = 0.001

0.001 × 43200 = 43.2 minutos

43.2 / 60 = 0.72 horas
```

**Interpretación:**

La aplicación puede fallar aproximadamente 43 minutos durante el mes.

Con este presupuesto podemos:

- Hacer mantenimiento de aproximadamente 30 minutos
- Tolerar 1-2 incidentes pequeños y controlados

#### Ejemplo 3: Sistema crítico con SLO 99.99%

```text
Error Budget = 100% - 99.99%
             = 0.01%

0.01% = 0.0001

0.0001 × 43200 = 4.32 minutos

4.32 / 60 = 0.072 horas
```

**Interpretación:**

La aplicación puede fallar solo alrededor de 4 minutos durante el mes.

Con este presupuesto:

- El mantenimiento debe hacerse prácticamente sin downtime
- Conviene utilizar estrategias como blue-green o canary deployment
- Apenas se puede tolerar un incidente muy pequeño

### Paso 2.3: Tabla completa

| SLO | Uptime = SLO | Error Budget % | Minutos/mes | Horas/mes | Qué significa |
|---|---:|---:|---:|---:|---|
| 99.0% | 99.0% | 1.0% | 432 | 7.2 | Startup, desarrollando rápido |
| 99.5% | 99.5% | **0.5%** | **216** | **3.6** | Servicio interno, menos crítico |
| 99.9% | 99.9% | 0.1% | 43.2 | 0.72 | Plataforma pública, usuarios importantes |
| 99.95% | 99.95% | **0.05%** | **21.6** | **0.36** | Sistema financiero, muy crítico |
| 99.99% | 99.99% | 0.01% | 4.32 | 0.072 | Sistema militar/médico, crítico para vida |

### Cálculo para SLO 99.5%

```text
Error Budget = 100% - 99.5%
             = 0.5%

0.5% = 0.005

0.005 × 43200 = 216 minutos

216 / 60 = 3.6 horas
```

### Cálculo para SLO 99.95%

```text
Error Budget = 100% - 99.95%
             = 0.05%

0.05% = 0.0005

0.0005 × 43200 = 21.6 minutos

21.6 / 60 = 0.36 horas
```

> **Nota:** En la tabla original aparecía 555 minutos para un SLO de 99.5%, pero aplicando la fórmula indicada el resultado correcto es **216 minutos**.

---

## Ejercicio 3: Usar Error Budget para decidir deploys

**Caso de uso:** Son las 14:00 del viernes y el equipo quiere hacer un deploy.

### Paso 3.1: Reporte de confiabilidad

Tenemos:

```text
SLO objetivo: 99.9%
Error Budget total/mes: 43.2 minutos

Días transcurridos: 25 de 30
```

Porcentaje del mes transcurrido:

```text
25 / 30 = 0.8333

≈ 83%
```

Error Budget esperado gastado:

```text
43.2 × 0.83 = 35.856

≈ 35.9 minutos
```

Error Budget disponible:

```text
43.2 - 35.9 = 7.3 minutos
```

### Paso 3.2: Evaluar el deploy

Histórico de deploys:

```text
Duración promedio del rollout: 3 minutos

Riesgo de incidente post-deploy: 2%

Duración promedio del incidente: 15 minutos
```

Incidente esperado por deploy:

```text
0.02 × 15 = 0.3 minutos
```

Costo esperado del deploy:

```text
3 + 0.3 = 3.3 minutos
```

Error Budget restante:

```text
7.3 - 3.3 = 4 minutos
```

### Decisión

✅ **SÍ PODEMOS DEPLOYAR**

Tenemos:

```text
Error Budget disponible: 7.3 minutos

Costo esperado del deploy: 3.3 minutos

Error Budget restante: 4 minutos
```

El despliegue todavía cabe dentro del Error Budget.

Sin embargo, el margen restante es pequeño, por lo que este debería considerarse uno de los últimos deploys riesgosos del mes.

Si ocurren varios incidentes adicionales, podríamos agotar el presupuesto de error.

---

## Conclusión

Para `devops-app` se propone como SLO principal:

```text
Disponibilidad objetivo: 99.9%
```

Esto permite un Error Budget mensual de:

```text
43.2 minutos
```

También se propone como objetivo de latencia:

```text
95% de las requests deben responder en menos de 200ms.
```

Los SLIs principales de `devops-app` son:

- Disponibilidad
- Latencia p95
- Confiabilidad de las operaciones
- Continuidad de los pods

Estos SLIs y SLOs permiten balancear la confiabilidad del servicio con la velocidad de entrega.

Mientras exista Error Budget disponible, el equipo puede continuar realizando cambios y deploys.

Si el Error Budget está cerca de agotarse, el equipo debe priorizar la estabilidad, corrección de errores y confiabilidad antes de desplegar nuevas funcionalidades.