<h1 align="center"> Backend Multimodal / JAKA Bridge </h1>
<p>
  <img alt="Static Badge" src="https://img.shields.io/badge/python-3.13%2B-3776AB?logo=python">
  <img alt="Static Badge" src="https://img.shields.io/badge/FastAPI-0.142.2-009688?logo=fastapi">
  <img alt="Static Badge" src="https://img.shields.io/badge/uv-0.12.7%2B-DE5FE9?logo=uv">
  <img alt="Static Badge" src="https://img.shields.io/badge/STATUS-COMPLETADO-green">
</p>

**Backend Multimodal / JAKA Bridge** es el servicio local de orquestación en **Python (FastAPI)** ejecutado en la Mini-PC de borde (*Edge*) para el sistema **Bartender Robótico (SteamLabs)**. Actúa como puente en tiempo real entre la **Interfaz Multimodal HCI (WPF, C#)**, el **Proveedor de pagos vía QR** (simulado dentro del alcance del proyecto), **Kong Gateway (YAML)** y el **COBOT JAKA**, manteniendo aisladas la latencia de interacción y la comunicación industrial.

## :nut_and_bolt:Componentes principales

- `Comunicación WebSocket (`ws`) y estado de pantallas:` intercambia estados de pantalla, catálogo, pedidos y estados del cobot de forma bidireccional con la interfaz WPF.
- `Sincronización del catálogo:` consulta periódicamente las actualizaciones del menú a través de Kong Gateway y difunde cambios en tiempo real.
- `Procesamiento de voz y audio:` escucha comandos bajo demanda, traduce acciones y reproduce respuestas sin bloquear el flujo principal[cite: 1, 2].
- `Gestión de pagos:` solicita y recibe el estado del cobro (aprobado o rechazado) con el proveedor QR simulado y notifica el resultado hacia el canal WebSocket.
- `Orquestador de pedidos y Driver Cobot (Modbus TCP):` valida condiciones del pedido, envía el código de bebida por Modbus TCP/IP al Cobot JAKA, lee confirmaciones/advertencias y retransmite el estado de ejecución.
- `Publicador de analítica:` encola y envía eventos, transacciones, errores o advertencias (HTTPS / JSON) hacia Kong Gateway.

## :hammer:Funcionalidades del proyecto

- `Selección multimodal unificada`: Permite pedir y cambiar entre pantalla táctil y comandos por voz en español en cualquier punto del flujo sin perder el contexto ni duplicar registros.
- `Escucha bajo demanda con calibración`: Ajusta el umbral de ruido ambiental del bar antes de capturar audio y aplica tolerancia fonética para resolver variaciones de pronunciación.
- `Síntesis de voz desacoplada`: Dispara respuestas habladas parametrizadas en tareas o hilos secundarios para que la locución no bloquee el socket ni la atención.
- `Sincronización en vivo de vistas`: Mantiene alineadas las pantallas, *snapshots* iniciales, avisos y transiciones con el estado real del sistema sin recurrir a *polling* HTTP.
- `Catálogo dinámico y validación previa`: Refresca la disponibilidad y el `codigo_modbus` de cada bebida antes de aceptar una orden, bloqueando ítems fuera de carta.
- `Prevención de órdenes duplicadas`: Rechaza pedidos repetidos o fuera de pantalla activa y controla la idempotencia ante mensajes duplicados.
- `Ciclo de cobro con expiración`: Abre sesiones de pago QR simuladas con TTL, maneja aprobaciones, rechazos, cancelaciones o *timeouts* y exige validación previa al servido.
- `Reintentos de pago sin pérdida de orden`: Ante fallos o rechazos de cobro, notifica el error y permite reintentar sin descartar la selección del cliente.
- `Inspección de seguridad previa al brazo`: Verifica el estado de reposo, disponibilidad y condiciones del Cobot JAKA antes de enviar comandos de preparación.
- `Ejecución y *handshake* por Modbus TCP/IP`: Sostiene una sesión persistente hacia el controlador, limpia el registro de orden al iniciar el preparado y monitorea el avance en tiempo real.
- `Traducción unificada de fallos y alertas`: Convierte códigos numéricos del robot (en progreso, completado, *warning* o paro de emergencia) y cortes de red en estados legibles para la UI y auditoría.
- `Cola resiliente de eventos y transacciones`: Desacopla la telemetría en una cola acotada con reintentos y descarte controlado para que caídas de red externas no frenen el flujo local.
- `Cierre con pausa y *cooldown*`: Coordina el fin de la dispensación, el resumen visual del pedido y el retorno controlado a la pantalla de bienvenida.
- `Trazabilidad y auditoría por evento`: Registra marcas de tiempo en UTC, tipo de suceso y contexto del cobot para alimentar reportes y paneles administrativos.

## :clipboard:Pre-requisitos

- `Sistema operativo:` Windows 11 en la Mini-PC de borde (para la operación integrada con la interfaz WPF y audio local)
- `Gestor y runtime de Python:` ```uv``` instalado y Python configurado según ```.python-version``` (referencia LTS 3.13)
- `Dependencias de entorno:` archivo ```pyproject.toml``` y ```uv.lock``` sincronizados, más variables de entorno en ```env```
- `Hardware y red local:` micrófono/parlantes para pruebas auditivas reales, acceso Ethernet en red local hacia el controlador del Cobot JAKA (Modbus TCP/IP) y conectividad HTTPS hacia Kong Gateway para catálogo/analítica. Si no cuenta con el cobot físico levantar el script de prueba ```fake_cobot.py```

## 	:wrench:Instalación

1. Instalar las dependencias y preparar el entorno
```bash
uv sync
```
2. Configurar las variables de entorno
```env
# Cobot JAKA (Modbus TCP/IP)
COBOT_HOST=192.168.1.50
COBOT_PORT=502
COBOT_SLAVE_ID=7
MODBUS_TIMEOUT=3.0
MODBUS_RETRIES=100
POLLING_INTERVAL=1.0
ORDER_TIMEOUT=12

# Kong Gateway y servicios
GET_CATALOG_URL=https://...
MICRO_URL=https://...
ANALYTICS_EVENTS_URL=https://...
ANALYTICS_TRANSACTIONS_URL=https://...
KONG_AUTH_KEY=llave-publica-ejemplo

# Pagos QR (simulados) y enlace público
PUBLIC_BASE_URL=http://
PAYMENT_TTL_SECONDS=
```
3. Levantar el servidor en modo de desarrollo
 ```bash
uv run uvicorn app.main:app --reload
```
3.1. Si necesita exponerlo a un puerto específico
```bash
uv run uvicorn app.main:app --host 0.0.0.0 --port 8888 --reload
```
4. En caso de no contar con el cobot levante el script de prueba ```fake_cobot.py```
```bash
uv run python -m app.scripts.fake_cobot.py
```
Puede realizar pruebas mediante la librería ```pytest```
```bash
uv run pytest test/ --cov=app --cov-report=term-missing --cov-fail-under=80
```

## Tecnología usadas

- [Python](https://docs.python.org/3/) (3.12): Lenguaje base para la orquestación local, procesamiento y servicios del backend
- [FastAPI](https://fastapi.tiangolo.com/): Framework web asíncrono para endpoints HTTP y canales WebSocket
- [Pydantic](https://docs.pydantic.dev/): Validación de esquemas y contratos JSON (DTOs)
- [Uvicorn](https://uvicorn.dev/): Servidor ASGI para ejecutar la aplicación en local
- [uv](https://docs.astral.sh/uv/): Gestor de entornos, dependencias y ejecución de comandos
- [WebSockets (RFC 6455)](https://datatracker.ietf.org/doc/html/rfc6455): Comunicación bidireccional en tiempo real con la interfaz HMI
- [pymodbus](https://pymodbus.readthedocs.io/): Cliente Modbus TCP/IP para la comunicación con el controlador del cobot
- [SpeechRecognition](https://pypi.org/project/SpeechRecognition/): Captura y transcripción de audio bajo demanda
- [TheFuzz](https://github.com/seatgeek/thefuzz): Coincidencia difusa para tolerancia a variaciones en comandos de voz
- [edge-tts](https://github.com/rany2/edge-tts): Síntesis de voz para respuestas habladas no bloqueantes
- [pytest](https://docs.pytest.org/): Ejecución de pruebas unitarias y de integración
- [black](https://black.readthedocs.io/): Formateo automático de código Python
- [Flake8](https://flake8.pycqa.org/): Análisis estático y control de estilo
- [GitHub Actions](https://docs.github.com/actions): Integración continua y validaciones automatizadas en el repositorio
