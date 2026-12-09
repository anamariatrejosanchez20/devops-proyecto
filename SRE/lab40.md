
# Lab S40 – Explorar el CNCF Landscape

## Objetivo

Conocer las herramientas del ecosistema Cloud Native y explorar soluciones de API Gateway y Streaming & Messaging.

## 1. CNCF Landscape

Página consultada: https://landscape.cncf.io/

## 2. Herramientas conocidas del curso

- **Kubernetes:** Orquestación de contenedores, despliegue y escalabilidad.
- **Helm:** Administración de aplicaciones Kubernetes mediante charts.
- **Prometheus:** Recolección y monitoreo de métricas.
- **Grafana:** Visualización de métricas mediante dashboards.
- **GitHub Actions:** Automatización de pipelines CI/CD.

## 3. API Gateway

### Kong

**Descripción:** API Gateway que permite administrar, proteger y enrutar solicitudes hacia servicios y APIs.

**Lenguajes:** Desarrollado principalmente con Lua. Permite extensiones mediante Lua y Go.

### Apache APISIX

**Descripción:** API Gateway de alto rendimiento que permite gestionar tráfico, autenticación, balanceo de carga y seguridad.

**Lenguajes:** Basado en Lua y Nginx. Admite extensiones con Lua y otros lenguajes mediante mecanismos específicos.

### Traefik

**Descripción:** Proxy inverso y API Gateway que facilita el enrutamiento automático del tráfico hacia aplicaciones y microservicios, especialmente en Docker y Kubernetes.

**Lenguajes:** Desarrollado en Go. Permite configurar aplicaciones desarrolladas en diferentes lenguajes mediante HTTP.

## 4. Streaming & Messaging

### Apache Kafka

**Descripción:** Plataforma distribuida para publicar, almacenar y procesar eventos en tiempo real.

**Lenguajes:** Java, Scala, Python, Go, JavaScript y C# mediante clientes y bibliotecas.

### NATS

**Descripción:** Sistema ligero de mensajería que permite la comunicación entre aplicaciones y microservicios. Incluye streaming persistente mediante JetStream.

**Lenguajes:** Go, JavaScript, TypeScript, Python, Java, C#, Rust y otros clientes.

### Apache Pulsar

**Descripción:** Plataforma distribuida de mensajería y streaming para procesar grandes cantidades de eventos con baja latencia.

**Lenguajes:** Java, Go, Python, C++, Node.js y C#.

## 5. Conclusión

El CNCF Landscape permite conocer herramientas que forman parte del ecosistema Cloud Native.

Las soluciones de API Gateway facilitan la administración y seguridad del tráfico entre servicios.

Las herramientas de Streaming & Messaging permiten comunicar aplicaciones y procesar eventos de manera eficiente.

Estas tecnologías son importantes para crear arquitecturas modernas, escalables y distribuidas.
