# Telemetría RC · Monitor de accidentes para un carro a control remoto

Sistema de telemetría para un carro RC con **ESP32**: el carro mide aceleración e inclinación, detecta eventos como frenadas, golpes, inclinaciones y vuelcos, y envía los datos a un servidor. Una interfaz web los muestra en tiempo real con un **modelo 3D del carro**, gráficas sincronizadas e historial de eventos.

Proyecto académico desarrollado en equipo (Grupo 11) en la UNEMI.

## Funcionalidades

- **Visor 3D** del carro con Three.js y tres cámaras (perspectiva, lateral y frontal).
- **Gráficas** de aceleración e inclinación sincronizadas con la reproducción.
- Reproductor con pausa, reinicio, velocidad variable y búsqueda en el tiempo.
- **Modo en vivo**: recibe las mediciones de una sesión del ESP32 cada 500 ms.
- **Simulador** de escenarios: marcha normal, frenada, impacto, inclinación y vuelco, con umbrales ajustables y comparación de corridas.
- **Historial** de eventos con búsqueda, filtros, paginación y vista de detalle.
- Exportación de mediciones a **Excel**.
- Interfaz adaptable a móvil y controlable con teclado.

## Tecnologías

| Área | Herramientas |
|---|---|
| Frontend | JavaScript · Vite · Three.js · Chart.js · ExcelJS |
| Backend | Node.js · Express |
| Base de datos | SQLite con migraciones y consultas SQL |
| Hardware | ESP32 · Arduino/PlatformIO · simulación del circuito en Wokwi |
| Pruebas | Pruebas del servidor con npm · verificación de la base con Python |

## Arquitectura

```text
ESP32 (firmware)  →  API Express  →  SQLite  →  Monitor web (Three.js + Chart.js)
```

```text
web/          interfaz: escenas 3D, gráficas, simulador y exportación
servidor/     API Express, validación del contrato y repositorio SQLite
firmware/     programa del ESP32, circuito de Wokwi y pruebas
contratos/    formato común de los datos (v1)
docs/         API, arquitectura, conexión del ESP32 y validación
evidencias/   resultados de las pruebas de cada escenario
```

El ESP32 decide y activa las alarmas locales (LED, buzzer y servo), de modo que la seguridad no depende de la conexión Wi-Fi.

## Ejecutar en local

Requisitos: Node.js 24.

```bash
npm ci
npm run dev        # abre http://127.0.0.1:5173
```

Otros comandos:

```bash
npm test                       # pruebas del servidor
npm run build                  # genera web/dist
python scripts/verificar_bd.py # verifica el esquema y los datos de prueba
```

La primera ejecución crea la base SQLite con dos eventos de ejemplo. Detalles de la API en [docs/API.md](docs/API.md) y de la conexión del ESP32 en [docs/CONEXION-ESP32.md](docs/CONEXION-ESP32.md).

## Mi participación

**Marcos Chulde** · [github.com/marcosinten](https://github.com/marcosinten): primera versión del sistema, visor 3D del carro y la carretera, integración de ramas y adaptación del circuito de Wokwi a la placa ESP32 DevKit V1 y a los materiales reales del equipo.
